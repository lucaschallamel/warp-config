# Warp Commands Directory

This directory contains organised AI-powered command workflows and automation scripts for the Warp terminal.

## Directory Structure

### Core Development Tools
- **`git/`** - Git version control workflows and shortcuts
- **`docker/`** - Docker container management and utilities
- **`k8s/`** - Kubernetes cluster operations and management
- **`dev/`** - Development environment setup and tools

### System & Utilities
- **`utils/`** - General purpose utilities and helper scripts
- **`system/`** - System administration and maintenance tasks
- **`file-mgmt/`** - File organisation and management tools
- **`web/`** - Web development and inspection tools

### Productivity & AI
- **`ai-creative/`** - Creative AI workflows (writing, image generation, etc.)
- **`communication/`** - Email, messaging, and communication helpers

## File Naming Convention

All command files follow a consistent kebab-case naming pattern:
- `category/action-target.yaml` (e.g., `git/commit-amend.yaml`)
- Keep names short, descriptive, and unique within their category
- Use present tense verbs for actions (e.g., `deploy`, `create`, `analyse`)

## Usage Guidelines

1. Each category has its own README.md explaining its purpose and available commands
2. Commands are designed to be context-aware and work with selected text when applicable
3. Most commands include appropriate creativity levels and error handling
4. Integration with external services uses the `@service{id=action}` pattern

## Maintenance

- Regularly review and update commands to ensure they remain current
- Add new commands to appropriate categories
- Update category READMEs when adding significant new functionality
- Follow the established naming conventions for consistency

---

*This command library is designed to enhance productivity and streamline common development workflows in Warp.*
