# EKS IAM Roles for Service Accounts Troubleshooting

## Symptoms
A pod receives AWS `AccessDenied`, cannot obtain credentials, or unexpectedly uses a node role.

## Checks
1. Confirm the service account annotation references the intended IAM role ARN.
2. Confirm the pod uses that service account.
3. Inspect the role trust policy for the cluster OIDC provider, namespace, and service-account subject.
4. Verify the OIDC provider exists in the account and matches the cluster issuer.
5. Check the IAM policy grants only the required actions and resources.

## Safe remediation
Correct the smallest mismatched trust-policy or service-account setting. Avoid wildcard principals and broad `AdministratorAccess` as a workaround.

## Verify
Restart only the affected workload if required, then test the exact AWS API operation and inspect CloudTrail for denied or successful calls. Do not print temporary credentials into logs.