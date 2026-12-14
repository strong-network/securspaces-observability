# Grafana dashboards for Citrix SecurSpaces

Example dashboards, recording rules and alert rules for monitoring a Citrix SecurSpaces deployment and
troubleshooting its workspaces. They're examples: adapt them to your environment. Citrix doesn't support them as
part of the product.

## Dashboard examples
![Overview dashboard](docs/overview.png)

![Workspace health dashboard](docs/workspace-health.png)


For the approach behind them, see [Monitor workspaces and the platform](https://docs.citrix.com/us/en/securspaces/administer/operations/monitoring.html)
in the SecurSpaces documentation.

## What's included

| Path | Content |
| --- | --- |
| `dashboards/` | Nine dashboards, numbered in the order to import them |
| `rules/loki-recording-rules.yaml` | Loki recording rules that turn start-up phases and stops into metrics |
| `alerts/alert-rules.json` | Two Grafana alert rules: home disk above 85%, and image pulls failing for one registry |

## The dashboards

They're organized in three layers, each dashboard named after the question it answers.

| # | Dashboard | Layer | Answers |
| --- | --- | --- | --- |
| 01 | Is anything wrong right now? | Overview | One screen of tiles for the platform, the workspaces, stops and alerts. Each tile opens the dashboard that explains it |
| 02 | Platform services and events | Platform and fleet | Readiness, restarts, CPU and memory of each SecurSpaces service; error lines by pattern; Kubernetes events |
| 03 | Node capacity | Platform and fleet | CPU, memory and disk per node; requested compared with allocatable; who loads each node; evictions |
| 04 | Workspace health | Platform and fleet | For a project or user: resource use (top 10 plus median and 95th percentile), home disks, start-up times, start-up failures |
| 05 | Why did my workspace stop? | Question | One row per stop with its cause: idle detection, user or platform, eviction, node problem |
| 06 | Why is my workspace slow to start, or not starting? | Question | The last start by phase, start-up tasks, the start-up timeline, and warnings raised during the start |
| 07 | Why is my workspace slow or running out of resources? | Question | CPU, throttling, memory, disk and network compared with all other workspaces, and the node it ran on |
| 08 | Why can't I connect to my workspace? | Question | Readiness of the workspace and its sidecar, IDE and SSH sessions, full disks, proxy activity |
| 09 | Workspace overview | One workspace in depth | Current state, a summary row linking to 05–08, lifecycle, network and logs |

The dashboards link to each other by their uids (`ss-overview`, `ss-why-stopped` and so on). Keep the uids when
you import, or the links break.

### Data points they use

| Data | Source | Used for |
| --- | --- | --- |
| `kube_pod_info`, `kube_pod_status_phase`, `kube_pod_status_ready`, `kube_pod_container_status_restarts_total`, `kube_pod_container_resource_requests` / `_limits`, `kube_pod_*_time`, `kube_node_*` | kube-state-metrics | Status, restarts and recreations, reservations, Kubernetes start-up timing, node capacity |
| `container_cpu_usage_seconds_total`, `container_cpu_cfs_*`, `container_memory_working_set_bytes`, `container_fs_writes_bytes_total`, `container_network_*`, `container_oom_events_total` | cAdvisor (kubelet) | Resource use, throttling, out-of-memory kills |
| `kubelet_volume_stats_used_bytes` / `_capacity_bytes` for `vol-ws-*` | kubelet | Home disk use |
| `node_cpu_seconds_total`, `node_memory_*`, `node_filesystem_*` | node-exporter | Node load and disk |
| `{stream="kubernetes-events"}` | Alloy `loki.source.kubernetes_events` | Evictions, deletions, failed probes, image pulls, scheduling |
| `{stream="pod-logs"}` with `service_name`, `pod`, `container` labels | Alloy `loki.source.kubernetes` | Platform errors, idle pauses, start-up phases, sessions, proxy activity |
| `securspaces:*` | The recording rules in `rules/` | Fleet start-up times and stops by cause |
| `GET /v1/workspace-statuses` | SecurSpaces API, through the Infinity data source | Project, User and Workspace filters, workspace names |

The log-based signals depend on SecurSpaces log messages, which aren't a stable interface. Check them after
each upgrade.

## Prerequisites

-  Grafana 11 or later.
-  Prometheus (or Mimir) and Loki, fed by Grafana Alloy with cluster metrics, cluster events and pod logs turned on,
   for example with the `k8s-monitoring` Helm chart. The dashboards expect the label names that chart produces:
   `stream`, `service_name`, `pod`, `container`, `namespace`.
-  Optional: the Infinity data source plugin and a SecurSpaces API token with platform-wide read access, for the
   Project and User filters. Without them, these filters stay empty; the rest of each dashboard still works with
   the Workspace filter.

## Install

1.  If you use the Project and User filters, install the Infinity plugin and create an Infinity data source with
    **Bearer token** authentication, your SecurSpaces API token, and your SecurSpaces URL in **Allowed hosts**.
1.  Import the dashboards in `dashboards/` in order: **Dashboards > New > Import**, upload the file, and pick:
    -  your Prometheus and Loki data sources, and the Infinity data source if you created one;
    -  your SecurSpaces URL, without a trailing slash;
    -  the pattern for your platform pods, `<helm release name>-.*`.
1.  Recommended for more than a few dozen workspaces: load `rules/loki-recording-rules.yaml` into the Loki ruler,
    and configure the ruler to remote-write to Prometheus. Until then, the fleet start-up and stop panels stay
    empty; the panels for a single workspace read the logs directly.
1.  Optional: create the alert rules in `alerts/alert-rules.json` with the Grafana alerting provisioning API,
    after you replace `<your-prometheus-uid>` and `<your-loki-uid>`, and add a contact point.

## Security

-  Keep these dashboards for administrators. Grafana can restrict who opens a dashboard, but not which workspaces
   a viewer sees in it, and workspace logs belong to the users who own them.
-  Some SecurSpaces services log HTTP requests. Mask `Authorization` and `Cookie` headers in Alloy before the logs
   are stored. The dashboards hide request dumps, but that doesn't remove them from Loki.
-  Give the Infinity data source a read-only token.
