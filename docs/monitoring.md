# Monitoring

## Overview

Monitoring is implemented using the kube-prometheus-stack Helm chart.

Components include:

* Prometheus
* Grafana
* Node Exporter
* kube-state-metrics
* Alertmanager

---

## Installation

```bash
helm install monitoring prometheus-community/kube-prometheus-stack
```

---

## Access Grafana

Expose Grafana:

```bash
kubectl patch svc monitoring-grafana \
-n monitoring \
-p '{"spec":{"type":"LoadBalancer"}}'
```

Retrieve the external endpoint:

```bash
kubectl get svc -n monitoring
```

---

## Default Credentials

Username:

```
admin
```

Retrieve the password:

```bash
kubectl get secret monitoring-grafana \
-n monitoring \
-o jsonpath="{.data.admin-password}" \
| base64 --decode
```

---

## Metrics Monitored

* CPU Utilization
* Memory Usage
* Node Health
* Pod Status
* Kubernetes Cluster Metrics
* Service Availability
