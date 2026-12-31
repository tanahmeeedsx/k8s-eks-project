# Amazon EKS: Pending Pod Runbook

## Goal
Find why a pod remains Pending in an EKS cluster. This guide is diagnostic; do not delete nodes or change capacity until the scheduling reason is understood.

## 1. Identify the scheduling event
```bash
kubectl get pods -A --field-selector=status.phase=Pending
kubectl describe pod <pod> -n <namespace>
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```
Read the Events section for messages such as insufficient CPU/memory, node selector mismatch, untolerated taint, unbound PVC, or topology constraint.

## 2. Check available capacity
```bash
kubectl get nodes -o wide
kubectl describe nodes
kubectl top nodes
kubectl get resourcequota,limitrange -n <namespace>
```
Compare pod requests—not just observed usage—with allocatable node resources. Check DaemonSet overhead and system-reserved capacity.

## 3. Check placement constraints
```bash
kubectl get pod <pod> -n <namespace> -o yaml
kubectl get nodes --show-labels
kubectl get pv,pvc -n <namespace>
```
Review nodeSelector, node affinity, taints/tolerations, pod affinity/anti-affinity, topology spread constraints, and PVC binding mode.

## 4. EKS-specific checks
- Confirm the managed node group or Fargate profile is active and in the expected subnets.
- Review Auto Scaling activity and EKS node group health in AWS.
- Confirm subnet IP capacity and relevant security-group/network configuration.
- Check cluster autoscaler or Karpenter events only if that component is installed.

## 5. Recovery
Choose the smallest justified correction: adjust an incorrect resource request, fix a label/toleration, restore storage binding, or resolve a confirmed node-group capacity issue. Follow change control for cluster-level changes.

## 6. Verify
```bash
kubectl get pod <pod> -n <namespace> -w
kubectl describe pod <pod> -n <namespace>
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```
Confirm scheduling, container readiness, and application health. Record the scheduler event, root cause, action, and whether capacity or IP headroom needs monitoring.

## Escalation
Escalate if multiple workloads are unschedulable, node provisioning is failing, or a storage/network change could affect other workloads.
