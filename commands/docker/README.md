# Docker Commands

Container management, Docker Compose workflows, and containerisation utilities.

## Purpose

This directory contains Docker-related commands for container lifecycle management, image operations, and Docker Compose orchestration. These commands simplify complex Docker workflows and provide intelligent container management.

## Available Commands

### Container Lifecycle
- **`container-run.yaml`** - Run containers with intelligent defaults
- **`container-stop-all.yaml`** - Safely stop all running containers
- **`container-logs.yaml`** - View and analyse container logs
- **`container-inspect.yaml`** - Inspect container configuration and status

### Image Management
- **`image-build.yaml`** - Build Docker images with optimisation hints
- **`image-prune.yaml`** - Clean up unused images and save space
- **`image-analyse.yaml`** - Analyse image layers and optimisation opportunities
- **`image-security-scan.yaml`** - Scan images for security vulnerabilities

### Docker Compose
- **`compose-up.yaml`** - Start services with dependency management
- **`compose-down.yaml`** - Stop services gracefully
- **`compose-logs.yaml`** - View aggregated service logs
- **`compose-validate.yaml`** - Validate compose file syntax and best practices

### Maintenance & Cleanup
- **`prune-all.yaml`** - Comprehensive Docker cleanup (containers, images, networks)
- **`system-info.yaml`** - Display Docker system information and resource usage
- **`network-manage.yaml`** - Manage Docker networks
- **`volume-backup.yaml`** - Backup and restore Docker volumes

## Best Practices

- Include resource limits and health checks in container commands
- Provide security scanning and vulnerability assessment
- Support multi-stage builds and optimisation suggestions
- Include cleanup and maintenance workflows

## Integration

These commands integrate with:
- Docker registries (Docker Hub, ECR, etc.)
- CI/CD pipelines for automated builds
- Monitoring and logging systems
- Security scanning tools

## Safety Features

- Confirmation prompts for destructive operations
- Automatic backup suggestions for important data
- Resource usage warnings and recommendations
- Best practice validation and suggestions

---

*Docker commands are designed to simplify container management while promoting security and best practices.*
