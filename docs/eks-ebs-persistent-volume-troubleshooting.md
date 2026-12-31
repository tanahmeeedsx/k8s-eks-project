# EKS EBS Persistent Volume Troubleshooting

## Symptoms
A pod remains Pending or reports volume attach/mount failures.

## Diagnose
```bash
kubectl describe pod <pod> -n <namespace>
kubectl get pvc,pv -n <namespace>
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

Check StorageClass provisioner, access mode, volume topology/AZ, CSI controller and node plugin health, IAM permissions, and available EBS attachment limits.

## Remediation
Fix the specific storage class, topology, CSI, or permission issue. Do not delete a PVC/PV as a first response; understand reclaim policy and data-retention implications.

## Verify
Confirm the volume is Bound and mounted, then validate application data access.