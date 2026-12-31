# EKS Horizontal Pod Autoscaler Troubleshooting

## Symptoms
HPA shows unknown metrics, does not scale, or remains at its replica limit.

## Diagnose
```bash
kubectl get hpa -A
kubectl describe hpa <name> -n <namespace>
kubectl top pods -n <namespace>
kubectl get apiservice
```

Check metrics-server health, resource requests, metric API availability, HPA events, min/max replicas, and workload readiness. For custom metrics, verify adapter and metric labels.

## Remediation
Restore metrics collection or correct requests/metric configuration. Increase max replicas only after checking cluster capacity and cost.

## Verify
Generate controlled load in a test environment and observe scale-up, stabilization, and scale-down behavior.