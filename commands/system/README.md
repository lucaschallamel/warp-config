# System Commands

System administration, monitoring, and maintenance tasks for macOS and Unix systems.

## Purpose

This directory contains commands for system administration, performance monitoring, maintenance tasks, and system configuration management.

## Available Commands

### System Monitoring
- **`performance-monitor.yaml`** - Monitor system performance metrics
- **`resource-usage.yaml`** - Analyse CPU, memory, and disk usage
- **`process-analyse.yaml`** - Analyse running processes and resource consumption
- **`network-monitor.yaml`** - Monitor network activity and connections

### System Maintenance
- **`cleanup-system.yaml`** - Clean temporary files and caches
- **`update-system.yaml`** - Update system packages and applications
- **`backup-system.yaml`** - Create system backups and snapshots
- **`repair-permissions.yaml`** - Fix file permissions and ownership issues

### Service Management
- **`service-status.yaml`** - Check status of system services
- **`service-restart.yaml`** - Restart services safely
- **`cron-manage.yaml`** - Manage cron jobs and scheduled tasks
- **`startup-manage.yaml`** - Manage startup items and services

### Security & Access
- **`firewall-status.yaml`** - Check and configure firewall settings
- **`user-manage.yaml`** - Manage user accounts and permissions
- **`ssh-setup.yaml`** - Configure SSH keys and access
- **`security-audit.yaml`** - Perform security audits and checks

### Hardware & Drivers
- **`hardware-info.yaml`** - Display hardware information and status
- **`driver-status.yaml`** - Check driver status and updates
- **`battery-health.yaml`** - Monitor battery health (laptops)
- **`thermal-monitor.yaml`** - Monitor system temperature

### Storage Management
- **`disk-analyse.yaml`** - Analyse disk usage and health
- **`storage-optimise.yaml`** - Optimise storage and free up space
- **`mount-manage.yaml`** - Manage mounted filesystems
- **`raid-status.yaml`** - Check RAID array status

### Logging & Diagnostics
- **`log-analyse.yaml`** - Analyse system logs for issues
- **`diagnostic-run.yaml`** - Run system diagnostics
- **`crash-analyse.yaml`** - Analyse crash reports and core dumps
- **`health-check.yaml`** - Comprehensive system health check

### Network Administration
- **`network-config.yaml`** - Configure network settings
- **`dns-manage.yaml`** - Manage DNS configuration
- **`vpn-setup.yaml`** - Configure VPN connections
- **`proxy-config.yaml`** - Configure proxy settings

## Best Practices

- Always include safety checks for destructive operations
- Provide detailed explanations for system changes
- Include rollback procedures where applicable
- Respect system security and permissions

## Safety Features

- Automatic backups before major changes
- Confirmation prompts for risky operations
- System state validation before modifications
- Detailed logging of all changes made

## Platform Support

Commands are optimised for:
- macOS (primary focus)
- Linux (Ubuntu, CentOS, etc.)
- Unix-like systems
- Cross-platform compatibility where possible

## Integration

These commands work with:
- System monitoring tools (htop, iostat, etc.)
- Package managers (Homebrew, apt, yum)
- Configuration management tools
- Backup and synchronisation services

---

*System commands are designed to simplify system administration while maintaining security and stability.*
