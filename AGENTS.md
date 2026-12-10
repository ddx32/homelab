# Notes for agents

## Home Assistant config

HA's `/config` is the `ssd-data` share on the NAS: `omv` (`10.0.40.201`),
`/export/ssd-data/homeassistant`. Editing it there is allowed; reach it with
`ssh jsolon@10.0.40.201`. Files under `.storage/` are root-only (`sudo`).

Since 2026.11, HTTP settings (`trusted_proxies` and friends) live in `.storage/http`,
managed in the UI under Settings > System > Network. The `http:` block was removed
from `configuration.yaml`; don't add it back (it is ignored, and an error from
2027.2.0). To edit `.storage/http` by hand, scale the deployment to 0 first, since
HA rewrites `.storage` while running, then scale back to 1.

`trusted_proxies` must include the k3s node IPs (`10.0.40.102`, `10.0.40.104`), not
just the pod CIDR. HA is `hostNetwork`, so when cloudflared runs on the other node its
traffic arrives SNATed to that node's IP and HA answers 400.

## Image upgrades

Pin a chart's image tag in its HelmChart manifest (`valuesContent.imageTag` in
`manifests/helm-controller-charts/`), not in `helm/<chart>/values.yaml`. An upgrade is
then a one-line manifest change plus `kubectl apply`, with no chart version bump or
chart release. Only bump the chart (`version` in `Chart.yaml` and the manifest) when the
templates change. A chart that hardcodes the tag in a template: move it to a value first.

## SQLite apps

Never put an app's SQLite database on NFS. Over NFSv3 every lock goes through omv,
so queries stall 10-30s (`context deadline exceeded`) in bursts. Navidrome and Prusa
Connect both hit this. Give the database a `local-path` PVC (`helm.sh/resource-policy:
keep`), pin the pod with `nodeSelector` to kube-worker (kube-captain is on pve, which
hard-freezes), and use `strategy: Recreate`. Seed an empty volume from the old NFS
copy in an init container that writes a marker only after a full copy. Use `cp -R`,
not `cp -a`: `-a` fails on the root-owned volume root, so the marker is never set and
the next restart copies the stale NFS database over the live one. After the move, the
NFS copy is out of date; it's only the seed source, not a backup.

The `local-path` volumes (Navidrome, Prusa Connect, Gatus, Jellyfin's `/config/data`)
share kube-worker's 20 GB root disk with container images and emptyDirs (Jellyfin's
transcoding `/cache`). An image pull can push it near full until the kubelet garbage
collects images; Jellyfin then refuses to start ("insufficient free space ... Required:
2GiB"). Check free space before adding another local volume or big image there
(`kubectl get --raw /api/v1/nodes/kube-worker/proxy/stats/summary`), and grow the disk
on holly rather than squeezing it.
