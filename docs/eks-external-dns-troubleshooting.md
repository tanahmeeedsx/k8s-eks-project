# ExternalDNS Troubleshooting

## Symptoms
Ingress or service records are missing, stale, or unexpectedly modified.

## Diagnose
- Inspect ExternalDNS pod readiness and logs.
- Confirm source resources and hostname annotations.
- Verify domain filters, provider configuration, and IAM permissions.
- Check ownership TXT records and DNS provider API errors.
- Confirm the target zone and record type.

## Remediation
Correct scope and permissions with least privilege. Use a dedicated ownership identifier to avoid collisions between controllers. Avoid broad domain filters and manual record deletion before understanding reconciliation behavior.

## Verify
Check the authoritative DNS answer and controller logs after reconciliation.