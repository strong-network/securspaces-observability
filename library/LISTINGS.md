# Grafana dashboard library: upload kit

Upload at grafana.com, signed in with the Citrix account. For each listing: upload the JSON file, paste the
name and description, add the screenshot, and set the links. Replace https://github.com/strong-network/securspaces-observability with the GitHub repo once it exists.

## 1. SecurSpaces – Is anything wrong right now?

- File: `dashboards/01-overview.json`
- Screenshot: `library/overview.png`
- Data sources: Prometheus, Loki

Description:

> Start-here dashboard for Citrix SecurSpaces operators. One screen of green, amber and red tiles for the
> platform services, nodes, workspaces, stops and alerts. Each tile links to the dashboard that explains it.
> Part of a set of nine dashboards: https://github.com/strong-network/securspaces-observability. Requires Grafana Alloy with cluster metrics, cluster events and
> pod logs (for example the k8s-monitoring Helm chart). Documentation:
> https://docs.citrix.com/us/en/securspaces/administer/operations/monitoring.html

## 2. SecurSpaces – Workspace health

- File: `dashboards/04-workspace-health.json`
- Screenshot: `library/workspace-health.png`
- Data sources: Prometheus, Loki, Infinity (optional)

Description:

> Fleet view of Citrix SecurSpaces workspaces, filtered by project and user: resource use (top 10 workspaces
> with median and 95th percentile), home disk use, start-up times by phase and start-up failures by cause and
> registry. Project and User filters need the Infinity plugin and a SecurSpaces API token. Part of a set of
> nine dashboards: https://github.com/strong-network/securspaces-observability. Fleet start-up panels use the recording rules in the repo.

## 3. SecurSpaces – Why did my workspace stop?

- File: `dashboards/05-why-stopped.json`
- Screenshot: none supplied yet; take one with a workspace selected, without user names in the filter bar
- Data sources: Prometheus, Loki, Infinity (optional)

Description:

> Answers "why did my workspace stop or restart?" for Citrix SecurSpaces: one row per stop with its cause
> (idle detection, user or platform, eviction, node problem), plus out-of-memory kills, crashes and platform
> restarts. Per-workspace stops by cause use the recording rules in the repo. Part of a set of nine dashboards:
> https://github.com/strong-network/securspaces-observability.

## After uploading

Send the three dashboard IDs; they go into the documentation and the repo README.
