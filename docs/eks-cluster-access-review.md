# EKS Cluster Access Review Checklist

## Inventory
List human and workload principals, access entries, legacy aws-auth mappings, Kubernetes RBAC bindings, and cluster-admin grants.

## Review
- Confirm each principal has an owner and business purpose.
- Remove stale users, roles, and bindings after owner approval.
- Prefer namespace-scoped roles over cluster-wide permissions.
- Separate deployment identities from human administrator identities.
- Review break-glass access and audit usage.

## Verification
Test allowed and denied operations with representative identities. Record reviewer, date, exceptions, and remediation owners.