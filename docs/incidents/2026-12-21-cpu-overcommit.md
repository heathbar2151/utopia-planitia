# KubeCPUOvercommit: CPU requests sized far above real use

| | |
|---|---|
| Date | 2026-12-21 |
| Alert | `KubeCPUOvercommit` (warning) |
| Impact | None. Actual CPU use was about 1.6 of 36 CPUs. The alert is about what the scheduler could place if a node died, not about load. |
| Status | Resolved |

## What happened

- 15:36 to 15:40: a new staying-fit instance (staying-fit-5, PR #148) rolled out: api, web and its own catalog.
- 15:48: `KubeCPUOvercommit` fired: "overcommitted CPU resource requests for Pods by 0.04 CPU shares and cannot tolerate node failure".
- 16:00 to 16:07: the fix (#150) rolled out. Rook restarted the mons, then the mgrs, then the OSDs one at a time. `CephOSDDownHigh` fired at 16:04 while each OSD restarted, and PGs were briefly `active+undersized+degraded`. Plex restarted at 16:07.
- 16:07: all 81 PGs `active+clean`, `HEALTH_OK`, no daemon restarts. Both alerts cleared.

## Root cause

The alert compares the sum of all pod CPU requests with the CPU that would be left after losing the biggest node. On three nodes of 11.95 allocatable CPU each, that's 23.90.

**Trigger:** staying-fit-5 added about 0.065 CPU of requests. Total requests went from 23.87 to 23.935, which is 0.035 over the line.

**Underlying condition:** a few workloads requested far more CPU than they use, so the cluster was already at the edge with almost nothing running:

| Workload | Requests (CPU) | Peak use, 30 days (CPU) |
|---|---|---|
| Ceph mons, 3 | 1.0 each (chart default) | about 0.03 each |
| Ceph OSDs, 3 | 1.0 each (chart default) | about 0.03 each |
| Ceph mgrs, 2 | 0.5 each | about 0.02 each |
| Ceph log collector sidecars | 0.1 each, one per daemon pod | negligible |
| Plex | 4.0 | 1.2 |

Rook-Ceph alone requested 11.6 CPU, nearly a whole node. Plex reserved a third of a node, although it transcodes on the iGPU. None of these set a CPU limit, so the requests only reserved scheduler capacity; they never throttled anything.

## Fix

Lower the CPU requests to match real use, with headroom (#150):

- Rook-Ceph (`cephClusterSpec.resources` in the rook-ceph-cluster HelmRelease): mon 250m, OSD 500m (extra room for recovery and backfill), mgr 250m, log collector 25m. Helm merges these with the chart defaults, so memory requests and limits are unchanged.
- Plex: 4000m to 1500m.

This frees about 7.7 CPU of requests. Rook restarts the mons and OSDs one at a time when their spec changes, and Plex restarts once.

Expect `CephOSDDownHigh` (critical) while each OSD restarts during a change like this. It clears once the OSD rejoins and the PGs recover, a few minutes in total on this cluster. A Pending OSD pod during the rollout is its init containers running, not a scheduling problem.

## Prevention

- [ ] Before a new app or instance merges, compare its CPU requests with the alert's margin (query below). New pods should request what they use, not a round number.
- [ ] Review chart default requests when adding a chart. Rook's defaults are sized for dedicated storage nodes, not a three-node homelab.
- [ ] After a week, check that no Ceph daemon or Plex sits near its new request for long periods.

## How to check

Margin before the alert fires (positive means it's firing):

```promql
sum(namespace_cpu:kube_pod_container_resource_requests:sum)
  - (sum(kube_node_status_allocatable{resource="cpu"}) - max(kube_node_status_allocatable{resource="cpu"}))
```

Requests against real use, per container:

```promql
sum by (namespace, container) (kube_pod_container_resource_requests{resource="cpu"})
max by (namespace, container) (max_over_time(rate(container_cpu_usage_seconds_total{container!=""}[5m])[30d:10m]))
```

After the Rook change, the CephCluster status should be `HEALTH_OK` with all PGs `active+clean`:

```sh
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph status
```
