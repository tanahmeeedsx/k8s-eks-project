# EKS ALB Ingress Troubleshooting

## Symptoms
Ingress has no address, targets are unhealthy, or requests return 4xx/5xx through the load balancer.

## Diagnose
- Inspect ingress events and AWS Load Balancer Controller logs.
- Verify ingress class, annotations, subnet discovery tags, and security groups.
- Check target type, health-check path/port, and backend service endpoints.
- Confirm controller IAM permissions and AWS API errors.
- Compare target health with pod readiness and application logs.

## Remediation
Correct the specific annotation, subnet, security-group, target, or health-check mismatch. Avoid broad security-group rules as a workaround.

## Verify
Confirm targets become healthy and test the public route with an application-level smoke test.