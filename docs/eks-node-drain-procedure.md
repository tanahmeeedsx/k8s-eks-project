# EKS Node Drain Procedure

## Pre-flight
- Identify workloads and owners on the node.
- Review PodDisruptionBudgets, replica health, and local storage.
- Confirm replacement capacity and cluster autoscaler behavior.
- Check DaemonSets and any workload that cannot be rescheduled.

## Procedure
Cordon the node, observe scheduling, then drain using the approved maintenance flags and workload-specific policy. Do not bypass PDB protections without explicit incident/change approval.

## Verification
Confirm pods are Ready on healthy nodes, critical services pass smoke tests, and the node can be safely replaced or returned to service. Record any blocked eviction and its cause.