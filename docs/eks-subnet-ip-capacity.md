# EKS Subnet IP Capacity Guide

## Why it matters
Insufficient subnet addresses can block pod networking, node provisioning, or load balancer creation.

## Review
Inspect subnet available IP counts, VPC CIDR allocations, ENI limits, CNI mode, prefix delegation configuration, and planned node/pod density.

## Planning
Estimate peak node and pod IP demand with growth and rollout headroom. Keep separate capacity for load balancers and other VPC resources.

## Verification
In a test environment, validate pod and node scale-out before production changes. Monitor available IPs and alert before capacity becomes critical.