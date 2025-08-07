# Warp Configuration Repository

This repository contains my personal Warp terminal configuration, including custom commands, workflows, themes, and keybindings.

## Structure

```
~/.warp/
├── commands/           # Custom Warp commands organised by category
├── workflows/          # Warp workflow configurations
├── themes/            # Custom themes
├── docker/            # Docker-related configurations
├── git/               # Git-related configurations
├── k8s/               # Kubernetes configurations
├── keybindings.yaml   # Custom keybindings
└── DYNAMIC_COMMANDS.md # Documentation for dynamic commands
```

## Commands Structure

The `commands/` directory is organised into logical categories:

- `ai-creative/` - AI and creative tools
- `communication/` - Communication and messaging tools
- `dev/` - Development tools and utilities
- `docker/` - Docker commands and workflows
- `file-mgmt/` - File management utilities
- `git/` - Git operations and workflows
- `k8s/` - Kubernetes commands
- `system/` - System administration commands
- `utils/` - General utilities
- `web/` - Web-related tools

## Installation

1. Clone this repository:
   ```bash
   git clone <repository-url> ~/.warp-config
   ```

2. Backup your existing configuration:
   ```bash
   mv ~/.warp ~/.warp.backup
   ```

3. Create symlink or copy the configuration:
   ```bash
   ln -s ~/.warp-config ~/.warp
   # OR
   cp -r ~/.warp-config ~/.warp
   ```

4. Restart Warp to load the new configuration.

## Sync Across Machines

This repository is designed to be synced across multiple machines. Simply clone and set up on each machine where you use Warp.

## Contributing

When adding new commands or making changes:

1. Follow the existing directory structure
2. Add appropriate YAML frontmatter to command files
3. Test commands before committing
4. Write descriptive commit messages

## CI/CD

This repository includes yamllint configuration to ensure YAML files are properly formatted.

---

*Maintained by: Lucas Challamel*
*Last updated: $(date '+%Y-%m-%d')*
