# EKS Cluster Autoscaler Troubleshooting

## Symptoms
Pods remain Pending even though Cluster Autoscaler is expected to add capacity, or nodes fail to scale down.

## Diagnose
- Inspect pending pod events and scheduling constraints.
- Review Cluster Autoscaler logs and deployment arguments.
- Verify node group discovery tags and IAM permissions.
- Check subnet IP capacity, instance quotas, and node-group min/max limits.
- Identify affinity, taint, resource-request, and topology constraints preventing placement.

## Remediation
Correct the specific discovery, permission, quota, or scheduling constraint. Avoid increasing maximum capacity without checking cost and quota impact.

## Verify
Observe a scale-up and scale-down in a controlled environment; confirm workloads become Ready and disruption budgets are respected.