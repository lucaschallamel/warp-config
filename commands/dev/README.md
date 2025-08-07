# Development Commands

Development environment setup, code analysis, and programming workflow tools.

## Purpose

This directory contains commands specifically designed for software development workflows, including environment setup, code analysis, testing, and development productivity tools.

## Available Commands

### Environment Setup
- **`env-setup.yaml`** - Set up development environments for different languages
- **`deps-install.yaml`** - Install project dependencies intelligently
- **`config-init.yaml`** - Initialise configuration files and settings
- **`venv-create.yaml`** - Create virtual environments (Python, Node.js, etc.)

### Code Analysis
- **`code-quality.yaml`** - Analyse code quality and suggest improvements
- **`dependency-audit.yaml`** - Audit dependencies for security and updates
- **`performance-profile.yaml`** - Profile application performance
- **`test-coverage.yaml`** - Generate and analyse test coverage reports

### Testing & QA
- **`test-run.yaml`** - Run tests with intelligent filtering and reporting
- **`test-generate.yaml`** - Generate test cases based on code analysis
- **`lint-fix.yaml`** - Run linters and fix issues automatically
- **`format-code.yaml`** - Format code according to style guidelines

### Database & Migration
- **`db-migrate.yaml`** - Run database migrations safely
- **`db-backup.yaml`** - Create database backups before changes
- **`db-seed.yaml`** - Seed databases with test or initial data
- **`schema-compare.yaml`** - Compare database schemas

### Build & Deploy
- **`build-optimise.yaml`** - Build projects with optimisation suggestions
- **`deploy-preview.yaml`** - Deploy to preview/staging environments
- **`assets-optimise.yaml`** - Optimise static assets (images, CSS, JS)
- **`bundle-analyse.yaml`** - Analyse build bundles and dependencies

### Documentation
- **`docs-generate.yaml`** - Generate API documentation automatically
- **`readme-update.yaml`** - Update README files with project information
- **`changelog-create.yaml`** - Generate changelogs from git history
- **`api-docs.yaml`** - Generate and validate API documentation

### Language-Specific
- **`python-venv.yaml`** - Python virtual environment management
- **`node-package.yaml`** - Node.js package management and scripts
- **`java-build.yaml`** - Java build tools (Maven, Gradle)
- **`go-mod.yaml`** - Go module management and building

## Best Practices

- Support multiple programming languages and frameworks
- Include security scanning and vulnerability checks
- Provide intelligent defaults based on project detection
- Support both development and CI/CD environments

## Integration

These commands integrate with:
- Popular IDEs and editors
- Version control systems
- CI/CD platforms
- Code quality tools
- Package managers and build systems

## Environment Detection

Commands automatically detect:
- Programming language and framework
- Existing configuration files
- Package manager type
- Testing framework in use

---

*Development commands are designed to streamline coding workflows and improve code quality across different programming languages and frameworks.*
