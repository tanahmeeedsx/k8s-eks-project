# EKS Cluster DNS Troubleshooting

## Symptoms
Pods cannot resolve service names or external hostnames.

## Diagnose
- Inspect CoreDNS pod readiness, logs, and deployment replicas.
- Check the `kube-dns` service and endpoints.
- Run `nslookup` or `dig` from a disposable pod.
- Review NetworkPolicy, node-local DNS, VPC resolver, and upstream forwarding configuration.
- Check node CPU/memory pressure and DNS request volume.

## Remediation
Restore healthy CoreDNS replicas and correct the specific service, policy, or upstream issue. Avoid restarting all nodes as a first response.

## Verify
Test cluster service discovery and external resolution from representative namespaces.