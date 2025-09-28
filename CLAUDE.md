# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Agent OS Commands

This is an Agent OS installation providing structured workflows for AI-driven development. Use these commands for different phases of product development:

### Core Commands
- `/plan-product` - Set the mission & roadmap for a new product
- `/analyze-product` - Set up the mission and roadmap for an existing product
- `/create-spec` - Create a detailed spec for a new feature with technical specifications
- `/create-tasks` - Create task breakdown from an approved feature spec
- `/execute-tasks` - Build and ship code for a new feature using TDD approach

### Installation Commands
- `curl -sSL https://raw.githubusercontent.com/buildermethods/agent-os/main/setup/base.sh | bash -s -- --claude-code --cursor` - Install Agent OS from scratch
- `~/.agent-os/setup/project.sh --claude-code` - Install Agent OS in a specific project directory

## Architecture Overview

Agent OS is a template and configuration system designed to standardize AI agent interactions for coding tasks. The system follows a structured approach:

### Directory Structure
- `.agent-os/instructions/` - Core execution templates and workflows
- `.agent-os/standards/` - Code style standards and best practices
- `.agent-os/commands/` - Command definitions that reference instruction files
- `.agent-os/claude-code/agents/` - Specialized Claude Code agents
- `.agent-os/setup/` - Installation and setup scripts
- `config.yml` - Main configuration with agent settings and project types

### Workflow System
The system uses a structured execution flow where commands reference detailed instruction files:

1. **Planning Phase** (`plan-product.md`, `analyze-product.md`) - Establish product vision and roadmap
2. **Specification Phase** (`create-spec.md`) - Create detailed technical specifications
3. **Task Creation** (`create-tasks.md`) - Break down specs into actionable tasks using TDD approach
4. **Execution Phase** (`execute-task.md`, `execute-tasks.md`) - Implement features systematically

### Execution Pattern
Each instruction file follows a standardized pattern:
- **Pre-flight checks** - Validate context and readiness
- **Step-by-step process flow** - Numbered steps with specific actions
- **Subagent integration** - Use specialized agents for specific tasks
- **Post-flight checks** - Verify completion and cleanup

### Specialized Agents
Available Claude Code agents in `claude-code/agents/`:
- `test-runner` - Execute tests and analyze failures
- `context-fetcher` - Retrieve relevant documentation sections
- `file-creator` - Create files with proper structure
- `git-workflow` - Handle git operations
- `project-manager` - Manage project-level tasks
- `date-checker` - Validate dates and timeframes

### Configuration System
The `config.yml` supports multiple project types with different instruction and standards paths. The default installation uses the "default" project type but can be customized for specific development patterns.

### Standards Integration
The system includes conditional code style and best practices that are selectively loaded based on:
- Current task requirements
- Technology stack in use
- File types being modified
- Development patterns being implemented

## Code Style Standards

This Agent OS installation includes comprehensive coding standards in `.agent-os/standards/code-style/`:

### Python Style (`python-style.md`)
- **Environment**: Use `uv` for package management with `.venv` activation
- **Code Organization**: Single responsibility functions, type hints, descriptive naming
- **Data Handling**: pandas for structured data, pathlib for file operations
- **Visualization**: matplotlib/seaborn with explicit figure configuration
- **Core Principles**: Minimal error handling, tab indentation, limited print statements

### JavaScript Style (`javascript-style.md`)
- **Modern Features**: ES6+ syntax, async/await, optional chaining, destructuring
- **Code Organization**: const/let usage, arrow functions, camelCase naming
- **Asynchronous Programming**: Promise handling, concurrent operations, error management
- **Performance**: Event delegation, DOM optimization, debouncing/throttling
- **Core Principles**: Minimal error handling, thoughtful commenting, simple function design

### Additional Standards
- `css-style.md` - CSS/styling guidelines
- `html-style.md` - HTML structure and semantic markup
- `best-practices.md` - Language-agnostic development principles

## Development Workflow

When working with Agent OS:

1. Start with `/analyze-product` for existing codebases or `/plan-product` for new products
2. Use `/create-spec` to define new features with technical details
3. Use `/create-tasks` to break down specifications into actionable items
4. Use `/execute-tasks` to implement features following TDD methodology
5. The system automatically handles test execution, code style compliance, and documentation

The workflow is designed to maintain consistency across different AI agents and ensure comprehensive feature development from conception to implementation. All code generated will follow the established style guidelines in the standards directory.