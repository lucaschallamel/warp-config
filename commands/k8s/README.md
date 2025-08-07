# Kubernetes Commands

Kubernetes cluster operations, pod management, and cloud-native workflows.

## Purpose

This directory contains Kubernetes commands for cluster management, application deployment, troubleshooting, and monitoring. These commands simplify complex kubectl operations and provide intelligent cluster insights.

## Available Commands

### Cluster Management
- **`cluster-info.yaml`** - Display cluster information and health status
- **`cluster-nodes.yaml`** - List and analyse cluster nodes
- **`cluster-resources.yaml`** - View cluster resource usage and capacity
- **`cluster-events.yaml`** - Monitor cluster events and alerts

### Pod Operations
- **`pod-logs.yaml`** - View and analyse pod logs with filtering
- **`pod-exec.yaml`** - Execute commands in running pods
- **`pod-describe.yaml`** - Get detailed pod information and troubleshooting
- **`pod-restart.yaml`** - Restart pods safely with rolling updates

### Deployment Management
- **`deploy-create.yaml`** - Create deployments with best practices
- **`deploy-update.yaml`** - Update deployments with rollback safety
- **`deploy-scale.yaml`** - Scale deployments based on metrics
- **`deploy-rollback.yaml`** - Rollback deployments to previous versions

### Service & Networking
- **`service-create.yaml`** - Create services with appropriate types
- **`ingress-setup.yaml`** - Configure ingress with SSL/TLS
- **`network-debug.yaml`** - Debug network connectivity issues
- **`port-forward.yaml`** - Set up port forwarding for debugging

### Configuration & Secrets
- **`config-manage.yaml`** - Manage ConfigMaps and configuration
- **`secret-create.yaml`** - Securely create and manage secrets
- **`env-inspect.yaml`** - Inspect environment variables and configuration
- **`rbac-check.yaml`** - Check RBAC permissions and access

### Monitoring & Troubleshooting
- **`resource-usage.yaml`** - Monitor resource usage across the cluster
- **`health-check.yaml`** - Perform comprehensive health checks
- **`debug-pod.yaml`** - Create debug pods for troubleshooting
- **`performance-analyse.yaml`** - Analyse cluster and application performance

## Best Practices

- Always include namespace context in commands
- Provide resource quotas and limits validation
- Include security and RBAC considerations
- Support multi-cluster configurations

## Integration

These commands work with:
- Popular Kubernetes distributions (EKS, GKE, AKS, etc.)
- Helm package manager
- Service mesh implementations (Istio, Linkerd)
- Monitoring systems (Prometheus, Grafana)
- CI/CD platforms

## Safety Features

- Dry-run options for destructive operations
- Resource validation before applying changes
- Automatic backup recommendations
- Context and namespace verification

---

*Kubernetes commands are designed to simplify cluster operations while maintaining production-grade reliability and security.*
