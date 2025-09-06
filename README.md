# 🚀 Kubernetes Troubleshooting Guide

> A practical collection of common Kubernetes issues and their solutions.

## 📋 Table of Contents

- [Pod Issues](#-pod-issues)
- [Service & Networking](#-service--networking)
- [Storage Problems](#-storage-problems)
- [Node Issues](#-node-issues)
- [Resource Management](#-resource-management)
- [Configuration Issues](#-configuration-issues)
- [Monitoring & Debugging](#-monitoring--debugging)
- [Quick Commands](#-quick-commands)
- [Useful Tools](#-useful-tools)

---

## 🐳 Pod Issues

### Pod CrashLoopBackOff

- When you see "CrashLoopBackOff," it means that kubelet is trying to run the container, but it keeps failing and crashing. After crashing, Kubernetes tries to restart the container automatically, but if the container keeps failing repeatedly, you end up in a loop of crashes and restarts, thus the term "CrashLoopBackOff."
- Liveness probes in Kubernetes are used to check the health of a container. If a liveness probe is incorrectly configured, it might falsely report that the container is unhealthy, causing Kubernetes to kill and restart the container repeatedly.
- **Check logs**: `kubectl logs <pod-name> --previous`
- **Misconfiguration**: incorrect environment variables,improper setup of service ports or volumes.
 - **Liveness probe failures**: Probe configuration wrong
- **Resource limits**: Pod hitting memory/CPU limits
- **Dependency issues**: Database/service connections failing

### ImagePullBackOff
 - When a kubelet starts creating containers for a Pod using a container runtime, it is possible the container is in Waiting state because of ImagePullBackOff.
 - The status ImagePullBackOff means that a container could not start because Kubernetes unable to pull a container image.
 - The BackOff part indicates that Kubernetes will keep trying to pull the image, with an increasing back-off delay until 300 seconds (5 minutes).
- **Invalid image name and tag**: Check image name and tag
- **Image name typos**: Common cause of failures
- **Registry access**: Pulling from a private registry without imagePullSecret


---

## 🌐 Service & Networking

### Service Not Accessible
- **Check service endpoints**: `kubectl get endpoints <service-name>`
- **Pod labels match**: Ensure service selector matches pod labels
- **Port configuration**: Verify targetPort matches container port
- **Network policies**: Check if policies are blocking traffic
- **DNS issues**: Test with service IP directly

### Ingress Issues
- **Ingress controller running**: Check controller pods status
- **Certificate problems**: TLS cert issues or expired certificates
- **Backend service**: Verify service exists and is healthy
- **Path routing**: Check ingress path configuration
- **DNS resolution**: Ensure domain points to ingress IP

### ClusterIP vs NodePort vs LoadBalancer
- **ClusterIP**: Internal cluster access only
- **NodePort**: Access via `<NodeIP>:<NodePort>`
- **LoadBalancer**: Cloud provider external load balancer
- **Check service type**: `kubectl get svc <service-name> -o yaml`

### Network Policy Debugging
- **Default deny**: Check if default deny policies exist
- **Label selectors**: Verify pod and namespace labels
- **Port specifications**: Ensure correct ports are allowed
- **Ingress/Egress rules**: Check traffic direction rules

---

## 💾 Storage Problems

### PVC Stuck in Pending
- **Storage class exists**: `kubectl get storageclass`
- **Insufficient storage**: Check available storage in cluster
- **Access modes**: Verify access mode compatibility
- **Node affinity**: Storage constraints and node placement
- **Provisioner issues**: Dynamic provisioning problems

### Volume Mount Failures
- **Path permissions**: Check directory permissions in container
- **Volume type**: Ensure volume type is supported
- **Node compatibility**: Some volumes require specific node features
- **Conflicting mounts**: Multiple pods trying to mount same volume

### Persistent Data Loss
- **Retention policy**: Check PV reclaim policy (Delete vs Retain)
- **Backup strategy**: Ensure proper backup procedures
- **Volume snapshots**: Use volume snapshot features
- **StatefulSet ordering**: Ensure proper pod ordering for databases

---

## 🖥️ Node Issues

### Node NotReady Status
- **Kubelet status**: `systemctl status kubelet` on node
- **Resource exhaustion**: Check CPU, memory, disk usage
- **Network connectivity**: Node can't reach API server
- **Container runtime**: Docker/containerd issues
- **Certificate problems**: Node certificates expired

### Node Drain Issues
- **PodDisruptionBudgets**: PDBs preventing pod eviction
- **DaemonSets**: Use `--ignore-daemonsets` flag
- **Local storage**: Pods with local storage won't drain
- **Force drain**: `kubectl drain <node> --force --delete-emptydir-data`

### High Resource Usage
- **Resource monitoring**: Use `kubectl top nodes`
- **Pod resource usage**: `kubectl top pods --all-namespaces`
- **System pods**: Check kube-system namespace resource usage
- **Node capacity**: Verify node has sufficient resources

---

## 📊 Resource Management

### Resource Quotas Exceeded
- **Check current usage**: `kubectl describe quota -n <namespace>`
- **Increase quotas**: Modify ResourceQuota objects
- **Clean up resources**: Delete unused resources
- **Split namespaces**: Distribute workloads across namespaces

### Out of Memory (OOM) Kills
- **Memory requests vs limits**: Set appropriate memory limits
- **Check pod metrics**: Monitor actual memory usage
- **Increase limits**: If application legitimately needs more memory
- **Optimize application**: Reduce memory footprint

### CPU Throttling
- **CPU requests vs limits**: Set appropriate CPU limits
- **Monitor CPU usage**: Use metrics to understand patterns
- **Vertical scaling**: Increase CPU limits if needed
- **Horizontal scaling**: Scale replicas instead of increasing limits

### Limit Ranges
- **Default limits**: Set sensible defaults for namespace
- **Min/Max constraints**: Prevent resource abuse
- **Ratio constraints**: Maintain reasonable request/limit ratios

---

## ⚙️ Configuration Issues

### ConfigMap/Secret Problems
- **Mount path conflicts**: Check for conflicting volume mounts
- **File permissions**: Ensure application can read mounted files
- **Update propagation**: Changes may take time to propagate
- **Base64 encoding**: Secrets must be base64 encoded
- **Size limits**: ConfigMaps have size limitations (1MB)

### RBAC Permission Denied
- **Service account**: Check pod service account
- **Role bindings**: Verify role is bound to service account
- **Cluster roles**: Some operations need cluster-level permissions
- **Namespace scope**: Ensure roles have correct namespace access
- **Test permissions**: `kubectl auth can-i <verb> <resource> --as=<user>`

### Environment Variable Issues
- **Variable names**: Check for typos in env var names
- **ConfigMap/Secret refs**: Verify referenced objects exist
- **Pod restart**: Changes require pod restart
- **Shell escaping**: Special characters in values

---

## 🔍 Monitoring & Debugging

### Essential Debug Commands
```bash
# Pod troubleshooting
kubectl describe pod <pod-name>
kubectl logs <pod-name> --previous
kubectl exec -it <pod-name> -- /bin/bash

# Service debugging
kubectl describe svc <service-name>
kubectl get endpoints <service-name>

# Node investigation
kubectl describe node <node-name>
kubectl top nodes
kubectl get events --sort-by='.lastTimestamp'

# Resource checking
kubectl get all --all-namespaces
kubectl describe quota --all-namespaces
```

### Log Analysis Tips
- **Use grep**: Filter logs for specific errors
- **Check timestamps**: Correlate events with issues
- **Previous container**: `--previous` flag for crashed containers
- **Multiple containers**: Specify container with `-c <container-name>`
- **Follow logs**: Use `-f` flag for real-time logs

---

## ⚡ Quick Commands

### Emergency Fixes
```bash
# Restart deployment
kubectl rollout restart deployment/<deployment-name>

# Scale to zero and back
kubectl scale deployment/<deployment-name> --replicas=0
kubectl scale deployment/<deployment-name> --replicas=3

# Force delete stuck pod
kubectl delete pod <pod-name> --grace-period=0 --force

# Emergency node drain
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data --force

# Quick resource check
kubectl get pods --all-namespaces | grep -v Running
```

### Useful Aliases
```bash
alias k='kubectl'
alias kgp='kubectl get pods'
alias kgs='kubectl get svc'
alias kgn='kubectl get nodes'
alias kdp='kubectl describe pod'
alias kl='kubectl logs'
alias kex='kubectl exec -it'
```

---

## 🛠️ Useful Tools

### Essential Tools
- **kubectl**: Primary CLI tool
- **kubectx/kubens**: Switch contexts and namespaces easily
- **stern**: Multi-pod log tailing
- **k9s**: Terminal-based cluster management
- **helm**: Package manager for Kubernetes
- **kustomize**: Configuration management

### Monitoring Tools
- **Prometheus + Grafana**: Metrics and dashboards
- **ELK Stack**: Centralized logging
- **Jaeger**: Distributed tracing
- **Kubernetes Dashboard**: Web UI for cluster management

### Debug Utilities
- **netshoot**: Network troubleshooting pod
- **debug containers**: Ephemeral debug containers
- **kubectl-debug**: Debug plugin for kubectl

---

## 📚 Quick Reference

### Pod Lifecycle States
- **Pending**: Waiting to be scheduled
- **Running**: Pod is running on a node
- **Succeeded**: All containers terminated successfully
- **Failed**: At least one container terminated with failure
- **Unknown**: Pod state cannot be obtained

### Common Exit Codes
- **0**: Success
- **125**: Container failed to run
- **126**: Container command not executable
- **127**: Container command not found
- **137**: Container received SIGKILL (OOM)
- **143**: Container received SIGTERM

---

## 🤝 Contributing

Feel free to add more troubleshooting scenarios and solutions! Each entry should include:
- Clear problem description
- Bullet-pointed diagnostic steps
- Practical solutions that work
- Relevant kubectl commands

## 📝 Notes

- Always check logs first: `kubectl logs <pod-name>`
- Events are your friend: `kubectl get events`
- When in doubt, describe it: `kubectl describe <resource-type> <resource-name>`
- Resource constraints solve 80% of issues
- RTFM: Read The Friendly Manual (Kubernetes docs are excellent!)

---

*Happy debugging! 🐛➡️✅*
