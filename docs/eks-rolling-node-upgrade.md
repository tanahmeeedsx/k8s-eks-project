# EKS Rolling Node Upgrade Guide

## Preparation
Check cluster version compatibility, node AMI, add-ons, workload replicas, PDBs, storage, and available replacement capacity. Confirm maintenance ownership and rollback/mitigation options.

## Execution
Upgrade a small node group or batch first. Cordon and drain nodes using approved procedures, respecting disruption budgets. Monitor scheduling, readiness, and application SLOs between batches.

## Completion
Verify all nodes are on the target version, workloads are healthy, and no pods remain unscheduled. Record AMI/version changes and any exceptions.