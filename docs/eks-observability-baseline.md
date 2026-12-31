# EKS Observability Baseline

## Cluster signals
Monitor node readiness, allocatable capacity, pod restarts, Pending pods, API server health, scheduler pressure, and autoscaler activity.

## Workload signals
Track request rate, errors, latency, saturation, readiness, and restart reasons for critical services.

## Collection design
Use consistent cluster/namespace/workload labels. Control metric cardinality and retention. Link alerts to runbooks and named owners.

## Validation
Simulate a node drain, failed deployment, and resource pressure in a test cluster. Confirm alerts are actionable and dashboards support diagnosis.