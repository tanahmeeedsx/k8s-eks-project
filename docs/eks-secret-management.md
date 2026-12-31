# EKS Secret Management Guidance

## Principles
Kubernetes Secret objects are not a complete secrets-management solution by themselves. Restrict API access, enable encryption at rest, and avoid committing secret values to Git.

## Recommended controls
- Use a managed secret store and a supported CSI or external-secrets integration where appropriate.
- Grant workloads access only to the specific secret paths they require.
- Rotate credentials and document ownership and expiry.
- Prevent secret values from appearing in pod logs, CI output, and rendered manifests.

## Verification
Test access boundaries with authorized and unauthorized service accounts. Confirm rotation reaches workloads safely and old credentials are revoked.