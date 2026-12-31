# Kubernetes Network Policy Basics

## Purpose
Limit pod-to-pod traffic to explicitly required flows.

## Before applying
- Confirm the CNI and cluster configuration enforce NetworkPolicy.
- Map ingress and egress dependencies, including DNS and observability.
- Test policies in a non-production namespace.

## Rollout
Start with a documented allow-list for required traffic. Apply a default-deny policy only after required flows are known. Add narrow ingress and egress rules using namespace and pod selectors.

## Verify
Test permitted and denied paths from representative pods. Watch DNS, service discovery, and application errors. Keep a rollback manifest and avoid assuming policy enforcement without testing.