# EKS IAM Authentication Troubleshooting

## Symptoms
A user or automation role cannot access the Kubernetes API, or receives an authorization error after authentication.

## Diagnose
Distinguish AWS authentication from Kubernetes authorization. Check caller identity, cluster access entries or legacy aws-auth mapping, IAM role assumption, and Kubernetes RBAC bindings.

## Remediation
Grant the minimum required cluster access policy or RBAC role to the correct principal. Verify role ARN format and session identity. Avoid granting cluster-admin to resolve a narrow access issue.

## Verify
Test the exact intended `kubectl` operation and confirm unrelated namespaces/resources remain inaccessible.