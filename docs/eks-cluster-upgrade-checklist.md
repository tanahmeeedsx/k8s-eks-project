# Amazon EKS Cluster Upgrade Checklist

## Before upgrade
- Confirm supported Kubernetes version transitions and add-on compatibility.
- Review deprecated API usage in manifests and Helm charts.
- Check control-plane and node-group health.
- Verify backups and recovery procedures for stateful workloads.
- Confirm maintenance window, owner, and rollback/mitigation plan.

## During upgrade
1. Upgrade the control plane following the AWS-supported sequence.
2. Update compatible cluster add-ons.
3. Roll node groups gradually; preserve PodDisruptionBudget constraints.
4. Watch pod readiness, scheduling, and application SLOs.

## After upgrade
- Verify node versions and Ready status.
- Run smoke tests for critical services.
- Check ingress, DNS, storage, and autoscaling.
- Record version changes and any follow-up work.

Do not start an upgrade if cluster health or recovery readiness is uncertain.