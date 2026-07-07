# Horizontal Pod Autoscaling

## Overview

The frontend service uses a Horizontal Pod Autoscaler (HPA) to automatically scale based on CPU utilization.

---

## Create HPA

```bash
kubectl autoscale deployment frontend \
--cpu-percent=50 \
--min=2 \
--max=5 \
-n boutique
```

---

## Verify

```bash
kubectl get hpa -n boutique
```

---

## Example Output

```
NAME       REFERENCE             TARGETS   MINPODS   MAXPODS   REPLICAS

frontend   Deployment/frontend   8%/50%    2         5         2
```

---

## Load Generation

The Online Boutique load generator continuously generates traffic, allowing HPA metrics to be observed in real time.

---

## Benefits

* Improved availability
* Better resource utilization
* Automatic scaling
* Cloud-native architecture
