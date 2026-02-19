# Grafana Dashboards

![Grafana](https://img.shields.io/badge/Grafana-%3E%3D10.0-orange?logo=grafana)
![License](https://img.shields.io/badge/License-MIT-green)
![Dashboards](https://img.shields.io/badge/Dashboards-10-blue)

Production-ready Grafana dashboards as code (JSON). Covers infrastructure monitoring, Kubernetes observability, application metrics (RED method), database monitoring, and cost overview. Ready for provisioning via ConfigMaps or Grafana API.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Dashboards](#dashboards)
- [Quick Start](#quick-start)
- [Provisioning](#provisioning)
- [Variables](#variables)
- [Kubernetes Deployment](#kubernetes-deployment)
- [Contributing](#contributing)
- [License](#license)

## Overview

Each dashboard provides:

- **Exportable JSON** compatible with Grafana >= 10.0
- **Template variables** for datasource, namespace, pod selection
- **Logically organized rows** with descriptive panels
- **Color-coded thresholds** for quick status identification
- **Cross-dashboard linking** for drill-down navigation
- **Panel descriptions** for self-documenting dashboards

## Prerequisites

- Grafana >= 10.0
- Prometheus datasource configured
- Appropriate exporters deployed

## Project Structure

```
grafana-dashboards/
├── dashboards/
│   ├── node-overview/
│   │   ├── dashboard.json
│   │   └── README.md
│   ├── kubernetes-cluster/
│   ├── kubernetes-namespace/
│   ├── kubernetes-workload/
│   ├── application-red/
│   ├── database-postgresql/
│   ├── database-redis/
│   ├── nginx/
│   ├── traefik/
│   └── cost-overview/
├── provisioning/
│   ├── dashboards.yml
│   └── datasources.yml
├── kubernetes/
│   ├── configmap-dashboards.yaml
│   └── grafana-values.yaml
└── README.md
```

## Dashboards

| Dashboard | Datasource | Exporter Required | Key Panels |
|-----------|-----------|-------------------|------------|
| **node-overview** | Prometheus | node_exporter | CPU, Memory, Disk, Network, Load |
| **kubernetes-cluster** | Prometheus | kube-state-metrics | Node status, Pod count, Resources |
| **kubernetes-namespace** | Prometheus | kube-state-metrics | Resources by namespace, Quotas |
| **kubernetes-workload** | Prometheus | kube-state-metrics | Deployments, Pod health, Replicas |
| **application-red** | Prometheus | App metrics | Request rate, Error rate, Duration |
| **database-postgresql** | Prometheus | postgres_exporter | Connections, Transactions, Cache |
| **database-redis** | Prometheus | redis_exporter | Memory, Commands, Keys, Clients |
| **nginx** | Prometheus | nginx_exporter | Requests/s, Connections, Status codes |
| **traefik** | Prometheus | Built-in metrics | Requests, Latency, Backends |
| **cost-overview** | Prometheus | kubecost/opencost | Cost by namespace, Trends |

## Quick Start

```bash
# Import via Grafana API
curl -X POST \
  http://grafana:3000/api/dashboards/db \
  -H "Authorization: Bearer $GRAFANA_API_KEY" \
  -H "Content-Type: application/json" \
  -d @dashboards/node-overview/dashboard.json
```

## Provisioning

```yaml
apiVersion: 1
providers:
  - name: default
    orgId: 1
    folder: Infrastructure
    type: file
    options:
      path: /var/lib/grafana/dashboards
      foldersFromFilesStructure: true
```

## Variables

| Variable | Type | Description |
|----------|------|-------------|
| `datasource` | datasource | Prometheus datasource selector |
| `namespace` | query | Kubernetes namespace filter |
| `pod` | query | Pod name filter |
| `instance` | query | Node/instance filter |
| `interval` | interval | Auto-adjusted time interval |

## Kubernetes Deployment

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-dashboard-node-overview
  labels:
    grafana_dashboard: "1"
data:
  node-overview.json: |
    { ... dashboard JSON ... }
```

## Contributing

1. Fork the repository
2. Export dashboard JSON (remove `id` and `uid`)
3. Include template variables
4. Submit a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
