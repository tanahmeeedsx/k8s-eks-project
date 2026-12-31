# EKS Backup and Recovery Plan

## Scope
Define recovery for cluster configuration, manifests, persistent data, secrets, and external dependencies.

## Preparation
Version control declarative manifests and infrastructure code. Identify persistent volumes and databases requiring application-consistent backups. Protect encryption keys and secret-store recovery paths.

## Recovery exercise
Restore into an isolated environment, recreate cluster infrastructure, apply workloads, restore data, and validate service dependencies.

## Success criteria
Measure RTO/RPO, confirm data integrity and access controls, and record gaps. A manifest backup alone does not protect persistent application data.