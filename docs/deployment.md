# Deployment Guide

## Prerequisites

* AWS Account
* AWS CLI configured
* kubectl
* eksctl
* Helm
* Docker (optional)

---

## Create EKS Cluster

```bash
eksctl create cluster \
--name microservices-demo \
--region us-east-1 \
--nodes 3 \
--node-type t3.small
```

---

## Verify Cluster

```bash
kubectl get nodes
kubectl get pods -A
```

---

## Install AWS Load Balancer Controller

```bash
helm install aws-load-balancer-controller ...
```

Verify:

```bash
kubectl get pods -n kube-system
```

---

## Deploy the Application

```bash
helm install onlineboutique .
```

Verify:

```bash
kubectl get pods -n boutique
kubectl get svc -n boutique
```

---

## Configure HTTPS

* Create an ACM certificate.
* Validate the domain.
* Attach the certificate to the AWS Load Balancer.
* Point the custom domain to the ELB using a CNAME record.

---

## Verify

* Application loads successfully.
* Pods are running.
* Services are healthy.
* Load Balancer is provisioned.
