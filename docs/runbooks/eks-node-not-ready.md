# Amazon EKS: Node NotReady Runbook

## Objective
Investigate an EKS worker node reporting NotReady. Preserve workload and node evidence before attempting remediation.

## 1. Identify the node condition
```bash
kubectl get nodes -o wide
kubectl describe node <node-name>
kubectl get events -A --sort-by=.lastTimestamp
```
Record Ready condition, transition time, reason, message, taints, and affected pods.

## 2. Inspect workload impact
```bash
kubectl get pods -A -o wide
kubectl get pods -A --field-selector=status.phase=Pending
kubectl get pdb -A
```
Determine whether workloads are unavailable, rescheduling, or blocked by disruption budgets. Do not drain or terminate a node until impact and replacement capacity are understood.

## 3. Check node and cluster signals
- Review kubelet and container runtime health using the approved node access method.
- Check disk, memory, and PID pressure conditions.
- Review VPC CNI and CoreDNS pod health.
- Check node group health, EC2 instance status checks, subnet IP availability, and Auto Scaling activity.
- Review recent AMI, launch template, security group, IAM role, and cluster upgrade changes.

## 4. Recovery decision
A NotReady condition can have several causes; do not assume the node should be replaced. Restore the failing dependency or configuration first. If replacement is required, follow the node group's supported procedure and confirm spare capacity and PodDisruptionBudget impact.

## 5. Verification
```bash
kubectl get nodes
kubectl describe node <node-name>
kubectl get pods -A -o wide
kubectl get events -A --sort-by=.lastTimestamp
```
Confirm the node is Ready, system DaemonSets are healthy, affected workloads are ready, and cluster-level error signals have returned to baseline.

Escalate when multiple nodes fail, control-plane connectivity is uncertain, or remediation risks a broad workload disruption.
