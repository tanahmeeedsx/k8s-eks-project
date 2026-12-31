# EKS Pending Pod Scheduling Guide

## Diagnose
```bash
kubectl describe pod <pod> -n <namespace>
kubectl get nodes
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

Read scheduler events for insufficient CPU/memory, taints, affinity, topology spread, PVC binding, quota, or unavailable node capacity. Compare requests with allocatable—not raw—node capacity.

## Remediation
Correct inaccurate resource requests, missing tolerations/affinity, storage topology, or quota. Add node capacity only after confirming autoscaler limits, subnet IP availability, and budget.

## Verify
Confirm the pod schedules, becomes Ready, and remains within the intended availability and capacity limits.