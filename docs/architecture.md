# Architecture

## Overview

This project deploys Google's Online Boutique microservices application on Amazon Elastic Kubernetes Service (EKS).

The application is exposed through an AWS Load Balancer and monitored using Prometheus and Grafana.

## Components

### Amazon EKS

* Managed Kubernetes Cluster
* Three worker nodes
* High availability across Availability Zones

### AWS Load Balancer

Provides external access to the frontend service.

Features:

* Internet-facing endpoint
* SSL termination using AWS ACM
* Routes traffic to Kubernetes services

### Kubernetes

Resources deployed:

* Deployments
* Services
* ReplicaSets
* Configurations
* Horizontal Pod Autoscaler

### Monitoring Stack

Monitoring is implemented using:

* Prometheus
* Grafana
* kube-state-metrics
* Node Exporter

The monitoring stack collects metrics for:

* CPU usage
* Memory usage
* Pod health
* Node health
* Cluster performance

### Autoscaling

The frontend service is configured with a Horizontal Pod Autoscaler.

Configuration:

* Minimum replicas: 2
* Maximum replicas: 5
* CPU utilization target: 50%

## Request Flow

1. User accesses the application through the custom domain.
2. DNS resolves to the AWS Load Balancer.
3. The Load Balancer forwards traffic to the Kubernetes frontend service.
4. The frontend communicates with backend microservices.
5. Prometheus continuously collects metrics from the cluster.
6. Grafana visualizes metrics through dashboards.
7. The Horizontal Pod Autoscaler increases or decreases frontend replicas based on CPU utilization.
