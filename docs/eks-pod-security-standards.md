# Kubernetes Pod Security Standards Guide

## Objective
Reduce container privilege and host access risks through namespace-level security policy.

## Review
Assess workloads for privileged mode, host namespaces, hostPath mounts, added Linux capabilities, privilege escalation, and root execution.

## Adoption
Start with audit/warn modes where supported, inventory violations, and remediate workloads. Enforce the appropriate Pod Security Standard only after owners validate compatibility.

## Verification
Test deployment admission, runtime behavior, and rollback. Document justified exceptions with owner, scope, expiry, and compensating controls.