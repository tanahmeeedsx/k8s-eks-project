# Kubernetes ResourceQuota Troubleshooting

## Symptoms
Pod or workload creation fails with quota exceeded errors.

## Diagnose
```bash
kubectl get resourcequota,limitrange -n <namespace>
kubectl describe resourcequota <name> -n <namespace>
kubectl get pods -n <namespace>
```

Compare requested CPU, memory, pod count, PVCs, and object counts with quota usage. Check whether a LimitRange injects defaults that increase requests.

## Remediation
Right-size requests based on observed usage, clean up genuinely obsolete resources, or request a reviewed quota increase. Do not remove quotas without understanding tenant and cost controls.

## Verify
Retry the intended deployment and confirm namespace usage remains within approved limits.