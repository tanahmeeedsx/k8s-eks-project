# EKS Pod Eviction Troubleshooting

## Symptoms
Pods are evicted due to node pressure or voluntary disruption.

## Diagnose
Inspect pod events, node conditions, kubelet logs, resource requests, ephemeral storage usage, and PDB status. Distinguish memory/disk pressure eviction from drain or autoscaler disruption.

## Remediation
Address the underlying resource pressure, right-size requests, clean up ephemeral storage safely, or add capacity. For voluntary disruption, review PDB and workload replica health. Do not disable eviction protections without understanding impact.

## Verify
Confirm node conditions recover and replacement pods become Ready.