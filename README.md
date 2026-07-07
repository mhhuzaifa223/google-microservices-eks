# 🚀 Google Microservices on Amazon EKS

Deploying Google's **Online Boutique** microservices application on **Amazon Elastic Kubernetes Service (EKS)** with **Helm**, **Horizontal Pod Autoscaler (HPA)**, **AWS Load Balancer**, **Prometheus**, and **Grafana**.

---

## 📌 Project Overview

This project demonstrates deploying a cloud-native microservices application on Amazon EKS following Kubernetes best practices.

The deployment includes:

* Amazon EKS Cluster
* Kubernetes Deployments & Services
* Helm Package Management
* AWS Load Balancer
* Horizontal Pod Autoscaler (HPA)
* Prometheus Monitoring
* Grafana Dashboards
* Redis
* Custom Domain Integration
* Amazon ACM SSL Certificate

---

## 🏗 Architecture

```mermaid
graph TD

    U[User Browser] -->|HTTPS| D[k8s.mhhuzaifa.com]

    D --> ELB[AWS Load Balancer]

    ELB --> FE[Frontend Service]

    FE --> PC[Product Catalog]
    FE --> CART[Cart Service]
    FE --> CUR[Currency Service]
    FE --> REC[Recommendation Service]
    FE --> SHIP[Shipping Service]
    FE --> PAY[Payment Service]
    FE --> CHECKOUT[Checkout Service]
    FE --> EMAIL[Email Service]
    FE --> ADS[Ad Service]

    CART --> REDIS[(Redis)]

    PROM[Prometheus] --> GRAF[Grafana]

    PROM --> FE
    PROM --> CART
    PROM --> PAY
    PROM --> REDIS

    HPA[Horizontal Pod Autoscaler] --> FE

    EKS[Amazon EKS] --> FE
    EKS --> PROM
    EKS --> GRAF

    style U fill:#e6f1fb,stroke:#185fa5
    style D fill:#e6f1fb,stroke:#185fa5
    style ELB fill:#e6f1fb,stroke:#185fa5

    style EKS fill:#ffe7d6,stroke:#b85a00

    style FE fill:#dff7e5,stroke:#16803c
    style PC fill:#dff7e5,stroke:#16803c
    style CART fill:#dff7e5,stroke:#16803c
    style CUR fill:#dff7e5,stroke:#16803c
    style REC fill:#dff7e5,stroke:#16803c
    style SHIP fill:#dff7e5,stroke:#16803c
    style PAY fill:#dff7e5,stroke:#16803c
    style CHECKOUT fill:#dff7e5,stroke:#16803c
    style EMAIL fill:#dff7e5,stroke:#16803c
    style ADS fill:#dff7e5,stroke:#16803c

    style REDIS fill:#faeeda,stroke:#854f0b

    style PROM fill:#eeedfe,stroke:#534ab7
    style GRAF fill:#eeedfe,stroke:#534ab7
    style HPA fill:#fff3b0,stroke:#b8860b
```

---

# ⚙️ Tech Stack

| Category          | Technology                |
| ----------------- | ------------------------- |
| Cloud             | AWS                       |
| Kubernetes        | Amazon EKS                |
| Package Manager   | Helm                      |
| Monitoring        | Prometheus                |
| Dashboard         | Grafana                   |
| Autoscaling       | Horizontal Pod Autoscaler |
| Load Balancer     | AWS Load Balancer         |
| DNS               | Custom Domain             |
| SSL               | AWS Certificate Manager   |
| Container Runtime | Docker                    |
| Database          | Redis                     |

---

# 📁 Project Structure

```text
google-microservices-eks/
├── architecture/
├── docs/
├── helm/
├── kubernetes/
├── microservices-demo/
├── screenshots/
├── scripts/
├── README.md
```

---

# 🚀 Deployment Steps

### 1. Create EKS Cluster

* Create VPC
* Create Managed Node Group
* Configure IAM Roles

---

### 2. Install AWS Load Balancer Controller

* Configure IAM Policy
* Create Service Account
* Install Controller using Helm

---

### 3. Deploy Online Boutique

```bash
helm install onlineboutique .
```

---

### 4. Verify Deployment

```bash
kubectl get pods -n boutique
kubectl get svc -n boutique
```

---

### 5. Configure Horizontal Pod Autoscaler

```bash
kubectl autoscale deployment frontend \
--cpu-percent=50 \
--min=2 \
--max=5 \
-n boutique
```

---

### 6. Install Monitoring Stack

```bash
helm install monitoring prometheus-community/kube-prometheus-stack
```

---

### 7. Access Grafana

Expose Grafana using a Kubernetes LoadBalancer service and log in using the generated administrator credentials.

---

# 📈 Monitoring

The monitoring stack includes:

* Prometheus
* Grafana
* Node Exporter
* kube-state-metrics

Metrics collected include:

* CPU Usage
* Memory Usage
* Pod Status
* Node Health
* Cluster Metrics

---

# 📊 Autoscaling

Horizontal Pod Autoscaler automatically scales the frontend deployment based on CPU utilization.

Configuration:

* Minimum Replicas: 2
* Maximum Replicas: 5
* Target CPU Utilization: 50%

---

# 📷 Screenshots

## Application

![Homepage](screenshots/01-homepage.png)

---

## Amazon EKS Nodes

![Nodes](screenshots/02-eks-nodes.png)

---

## Running Pods

![Pods](screenshots/03-pods.png)

---

## Kubernetes Services

![Services](screenshots/04-services.png)

---

## Horizontal Pod Autoscaler

![HPA](screenshots/05-hpa.png)

---

## Grafana Dashboard

![Grafana](screenshots/06-grafana-dashboard.png)

---

## Amazon EKS Console

![EKS Console](screenshots/07-eks-console.png)

---

# 🎯 Skills Demonstrated

* Amazon EKS
* Kubernetes
* Helm
* AWS Load Balancer
* Prometheus
* Grafana
* Horizontal Pod Autoscaler
* AWS IAM
* Amazon ACM
* Kubernetes Services
* DNS Configuration
* Cloud Native Monitoring

---

# 📚 Future Improvements

* ArgoCD GitOps Deployment
* AWS Application Load Balancer Ingress
* ExternalDNS
* Cert Manager
* Loki Log Aggregation
* Jaeger Distributed Tracing
* KEDA Event-Driven Autoscaling

---

## 👨‍💻 Author

**Muhammad Huzaifa**

DevOps & Cloud Engineer
