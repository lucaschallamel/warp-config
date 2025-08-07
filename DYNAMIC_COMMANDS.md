# Dynamic Warp Commands with Placeholders

This directory contains parameterized Warp commands that use placeholder syntax `{{parameter_name}}` for dynamic values.

## Kubernetes Commands (`k8s/`)

### get-pods.yaml
- **Placeholders**: `{{namespace}}`
- **Command**: `kubectl get pods -n {{namespace}}`
- **Description**: List all pods in a chosen namespace

### describe-pod.yaml
- **Placeholders**: `{{pod_name}}`, `{{namespace}}`
- **Command**: `kubectl describe pod {{pod_name}} -n {{namespace}}`
- **Description**: Get detailed information about a specific pod

### get-logs.yaml
- **Placeholders**: `{{pod_name}}`, `{{namespace}}`, `{{lines}}`
- **Command**: `kubectl logs {{pod_name}} -n {{namespace}} --tail={{lines}}`
- **Description**: Retrieve logs from a pod with configurable line count

### scale-deployment.yaml
- **Placeholders**: `{{deployment_name}}`, `{{replicas}}`, `{{namespace}}`
- **Command**: `kubectl scale deployment {{deployment_name}} --replicas={{replicas}} -n {{namespace}}`
- **Description**: Scale a deployment to specified replicas

### port-forward.yaml
- **Placeholders**: `{{service_name}}`, `{{remote_port}}`, `{{local_port}}`, `{{namespace}}`
- **Command**: `kubectl port-forward service/{{service_name}} {{local_port}}:{{remote_port}} -n {{namespace}}`
- **Description**: Forward local port to cluster service

### get-services.yaml
- **Placeholders**: `{{namespace}}`, `{{output_format}}`
- **Command**: `kubectl get services -n {{namespace}} -o {{output_format}}`
- **Description**: List services with custom output format

### exec-pod.yaml
- **Placeholders**: `{{pod_name}}`, `{{namespace}}`, `{{shell}}`
- **Command**: `kubectl exec -it {{pod_name}} -n {{namespace}} -- {{shell}}`
- **Description**: Execute interactive shell in pod

### get-deployments.yaml
- **Placeholders**: `{{namespace}}`, `{{output_format}}`
- **Command**: `kubectl get deployments -n {{namespace}} -o {{output_format}}`
- **Description**: List deployments with custom output format

## Docker Commands (`docker/`)

### run-container.yaml
- **Placeholders**: `{{image}}`, `{{port}}`, `{{container_port}}`, `{{container_name}}`, `{{tag}}`
- **Command**: `docker run -d -p {{port}}:{{container_port}} --name {{container_name}} {{image}}:{{tag}}`
- **Description**: Run container with port mapping

### build-image.yaml
- **Placeholders**: `{{image_name}}`, `{{tag}}`, `{{dockerfile_path}}`
- **Command**: `docker build -t {{image_name}}:{{tag}} {{dockerfile_path}}`
- **Description**: Build Docker image with custom tag

## Git Commands (`git/`)

### create-branch.yaml
- **Placeholders**: `{{branch_name}}`
- **Command**: `git checkout -b {{branch_name}} && git push -u origin {{branch_name}}`
- **Description**: Create and push new branch

### commit-changes.yaml
- **Placeholders**: `{{change_type}}`, `{{message}}`
- **Command**: `git add . && git commit -m "{{change_type}}: {{message}}"`
- **Description**: Stage and commit with formatted message

## Usage Notes

1. When using these commands in Warp, you'll be prompted to fill in the placeholder values
2. Placeholders use double curly brace syntax: `{{placeholder_name}}`
3. Common placeholder examples:
   - `{{namespace}}`: kubernetes namespace (e.g., "default", "production")
   - `{{pod_name}}`: pod name (e.g., "nginx-deployment-abc123")
   - `{{output_format}}`: kubectl output format (e.g., "wide", "yaml", "json")
   - `{{lines}}`: number of log lines (e.g., "100", "50")
   - `{{shell}}`: shell command (e.g., "/bin/bash", "/bin/sh")

## Validation

To validate these commands work correctly:
1. Open Warp terminal
2. Use the command palette or type the command
3. Warp should prompt you to fill in the placeholder values
4. Verify the final command looks correct before execution
