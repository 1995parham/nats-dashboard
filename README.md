<h1 align="center">NATS Dashboards</h1>

<p align="center">
  <img src="https://img.shields.io/github/actions/workflow/status/1995parham/nats-dashboard/test.yaml?label=test&logo=github&style=for-the-badge&branch=main" alt="GitHub Workflow Status" />
</p>

## Introduction

Two Grafana dashboards for [NATS](https://nats.io) on Kubernetes, and a Helm chart that installs them as [Grafana Operator](https://grafana.github.io/grafana-operator/) `GrafanaDashboard` resources:

- **NATS** (`dashboards/nats.json`): servers and versions, traffic, clients, routes and slow consumers, JetStream storage and API, the meta group and Raft placement (stream and consumer leaders per server, leader changes, replica lag), streams (publish rate, fill), consumers (pending, ack pending, redeliveries, stalled consumers) and the pods (CPU, throttling, memory, restarts, volumes). Each panel that needs it says what a healthy value is and what to do when it is not.
- **NACK** (`dashboards/nack.json`): the [NACK](https://github.com/nats-io/nack) JetStream controller and the streams it manages. NACK exposes no metrics, so this dashboard shows the controller's pod and the state of its streams from the NATS exporter.

The dashboards came from running production NATS clusters, where they replaced hand-written queries during upgrades and incidents.

## Metrics they need

- [prometheus-nats-exporter](https://github.com/nats-io/prometheus-nats-exporter) as the sidecar of the official [NATS Helm chart](https://github.com/nats-io/k8s) (`promExporter.enabled: true`), with `varz`, `connz`, `routez`, `subz` and `jsz=all`, scraped with `namespace`, `pod` and `job` labels (a `PodMonitor` does this).
- kube-state-metrics, cAdvisor and the kubelet volume metrics, as most Kubernetes Prometheus setups have them.
- Optional: [nats-surveyor](https://github.com/nats-io/nats-surveyor) for the JetStream advisories (leader elections, lost quorum) on the NACK dashboard.

The variables find the namespaces, jobs, pods, accounts and streams from the metrics, so nothing is fixed to one installation.

## Install

Import the JSON files in Grafana as they are, or install the chart where a Grafana Operator runs:

```bash
helm install nats-dashboard ./charts/nats-dashboard \
  --set folderUID=<grafana folder uid> \
  --set datasource=<prometheus datasource uid>
```

| Value | Default | Meaning |
|---|---|---|
| `instanceSelector` | `matchLabels: {dashboards: grafana}` | the labels of the `Grafana` resource that takes the dashboards |
| `allowCrossNamespaceImport` | `true` | let a Grafana in another namespace take them |
| `folderUID` | empty | the Grafana folder; empty is the operator's default |
| `resyncPeriod` | `10m` | how often the operator writes them again |
| `datasource` | empty | the uid of the Prometheus datasource selected first |
| `dashboards.<name>.enabled`, `.uid`, `.title` | both on, `nats-cluster`, `nats-nack` | which dashboards, and their uid and title; keep an existing uid to keep its links |

The operator overwrites changes made in the Grafana UI. Change the JSON here, or a copy of it, instead.

## License

Apache License 2.0, as NATS itself.
