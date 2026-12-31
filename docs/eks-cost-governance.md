# EKS Cost Governance Guide

## Cost dimensions
Track worker compute, control-plane charges where applicable, EBS, load balancers, NAT gateways, data transfer, logs, and idle capacity.

## Controls
- Apply consistent cluster, namespace, team, and environment tags where supported.
- Right-size requests and node groups using observed utilization.
- Review unused load balancers, volumes, and public IP resources.
- Use autoscaling with safe minimum capacity and disruption controls.
- Set budgets and anomaly alerts for material spend changes.

## Review
Evaluate cost alongside availability, latency, and recovery objectives; do not optimize spend by removing required redundancy.