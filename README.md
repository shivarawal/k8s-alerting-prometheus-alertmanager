#  Kubernetes Alerting Stack (Prometheus + Alertmanager + Slack)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Project Overview

This repository contains the ALERTING layer of a Kubernetes monitoring setup.

It integrates:

• Prometheus (monitoring & alert evaluation)
• Alertmanager (alert routing & notification management)
• Slack (real-time alert notifications)

This alerting stack works together with monitoring stack:

Goal:

Separate Monitoring and Alerting layers like real production DevOps architecture.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Monitoring vs Alerting (Concept)

Monitoring = Collect metrics + visualize dashboards.

Example:

Node Exporter → Prometheus → Grafana

Alerting = Detect problems automatically and notify teams.

Example:

Prometheus → Alertmanager → Slack

Why separate?

• Clean architecture
• Better scalability
• Real industry practice
• Easier maintenance

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Architecture Flow

Node Exporter
      ↓
Prometheus (Evaluates alert rules)
      ↓
Alertmanager (Handles alert routing)
      ↓
Slack Channel (#all-devops)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Repository Structure

k8s-alerting-prometheus-alertmanager/

   alertmanager/
        alertmanager-config.yaml
        alertmanager-deployment.yaml

   README.md

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Prerequisites

Before using this project:

• Kubernetes cluster (kubeadm based)
• Prometheus already deployed
• Monitoring repository configured
• Slack workspace

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Slack Setup (Step-by-Step)

STEP 1 — Create Slack Workspace

1. Open https://slack.com/get-started
2. Create workspace (Example: DevOps Lab)
3. Create channel (Example: #all-devops)

STEP 2 — Create Slack App

1. Open https://api.slack.com/apps
2. Click Create New App
3. Choose From Scratch
4. App Name: prometheus-alerts
5. Select workspace

STEP 3 — Enable Incoming Webhook

1. Go to Incoming Webhooks section
2. Activate Incoming Webhooks = ON
3. Click Add New Webhook to Workspace
4. Select channel (#all-devops)
5. Click Allow

Slack generates webhook URL:

https://hooks.slack.com/services/XXXXXX

IMPORTANT:
Do NOT push real webhook URL into GitHub.

STEP 4 — Update Alertmanager Config

Edit:

alertmanager-config.yaml

Replace placeholder webhook with real webhook URL.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Kubernetes Deployment

Apply configurations:

kubectl apply -f alertmanager/alertmanager-config.yaml
kubectl apply -f alertmanager/alertmanager-deployment.yaml

Verify:

kubectl get pods -n monitoring

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Related Monitoring Repository

https://github.com/shivarawal/k8s-monitoring-prometheus-grafana

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
