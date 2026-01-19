# CLAUDE.md - AI Assistant Guide

This file provides comprehensive documentation about the codebase structure, development workflows, and conventions for AI assistants working on this project.

**Last Updated:** 2026-01-19
**Repository:** Claude-Code
**Status:** New Repository

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Tech Stack](#tech-stack)
4. [Development Workflows](#development-workflows)
5. [Code Conventions](#code-conventions)
6. [Testing Strategy](#testing-strategy)
7. [Build & Deployment](#build--deployment)
8. [Common Tasks](#common-tasks)
9. [AI Assistant Guidelines](#ai-assistant-guidelines)
10. [Troubleshooting](#troubleshooting)

---

## Project Overview

### Purpose
*[To be filled: Describe the main purpose and goals of this project]*

### Key Features
*[To be filled: List the main features and capabilities]*

### Target Users
*[To be filled: Who will use this software?]*

---

## Codebase Structure

```
/
├── src/              # Source code
├── tests/            # Test files
├── docs/             # Documentation
├── config/           # Configuration files
└── scripts/          # Build and utility scripts
```

*[To be updated: Add actual directory structure as it develops]*

### Key Directories

- **`src/`** - [Description of source organization]
- **`tests/`** - [Testing structure]
- **`docs/`** - [Documentation files]

### Important Files

- **`README.md`** - Project introduction and setup instructions
- **`CLAUDE.md`** - This file - AI assistant documentation
- **`package.json`** / **`requirements.txt`** / **`Cargo.toml`** - [Dependency management]

---

## Tech Stack

### Core Technologies
*[To be filled: List primary languages, frameworks, and tools]*

**Example:**
- **Language:** [JavaScript, Python, Rust, etc.]
- **Framework:** [React, Express, Django, etc.]
- **Database:** [PostgreSQL, MongoDB, etc.]
- **Build Tools:** [Webpack, Vite, etc.]

### Development Dependencies
*[To be filled: List dev tools, linters, formatters]*

### External Services
*[To be filled: APIs, cloud services, third-party integrations]*

---

## Development Workflows

### Getting Started

```bash
# Clone repository
git clone [repository-url]

# Install dependencies
[package manager install command]

# Run development environment
[dev command]
```

### Branch Strategy

- **`main`** - Production-ready code
- **`develop`** - Integration branch for features
- **`feature/*`** - Feature branches
- **`fix/*`** - Bug fix branches
- **`claude/*`** - AI assistant working branches

### Commit Conventions

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add new feature
fix: resolve bug in component
docs: update documentation
refactor: restructure code without behavior change
test: add or update tests
chore: maintenance tasks
```

**Example:**
```
feat: implement user authentication
fix: resolve memory leak in data processing
docs: update API documentation
```

### Pull Request Process

1. Create feature branch from `main` or `develop`
2. Implement changes with clear commits
3. Write/update tests
4. Update documentation
5. Create PR with descriptive title and body
6. Request review
7. Address feedback
8. Merge after approval

---

## Code Conventions

### General Principles

1. **Readability First** - Code should be self-documenting
2. **DRY (Don't Repeat Yourself)** - Avoid duplication
3. **KISS (Keep It Simple, Stupid)** - Prefer simple solutions
4. **YAGNI (You Aren't Gonna Need It)** - Don't over-engineer

### Naming Conventions

*[To be filled: Project-specific naming rules]*

**Example:**
- **Variables:** `camelCase` for JavaScript, `snake_case` for Python
- **Functions:** Descriptive verb phrases (`getUserData`, `process_input`)
- **Classes:** `PascalCase` (`UserController`, `DataProcessor`)
- **Constants:** `UPPER_SNAKE_CASE` (`MAX_RETRY_COUNT`)
- **Files:** Match primary export or content (`userService.js`, `auth_handler.py`)

### Code Style

*[To be filled: Linting rules, formatters]*

**Example:**
- Use [ESLint/Prettier/Black/Rustfmt]
- Indentation: [2/4 spaces, tabs]
- Line length: [80/100/120 characters]
- Trailing commas: [Yes/No]

### Documentation Standards

- **Functions:** Document purpose, parameters, return values, exceptions
- **Classes:** Describe responsibility and key methods
- **Modules:** Explain module purpose and exports
- **Complex Logic:** Add inline comments explaining "why", not "what"

**Example:**
```javascript
/**
 * Processes user authentication credentials
 * @param {string} username - User's username
 * @param {string} password - User's password
 * @returns {Promise<User>} Authenticated user object
 * @throws {AuthError} If credentials are invalid
 */
async function authenticateUser(username, password) {
  // Implementation
}
```

---

## Testing Strategy

### Test Types

*[To be filled: Testing approach]*

1. **Unit Tests** - Test individual functions/classes
2. **Integration Tests** - Test component interactions
3. **E2E Tests** - Test complete user workflows
4. **Performance Tests** - Benchmark critical operations

### Running Tests

```bash
# Run all tests
[test command]

# Run specific test file
[test file command]

# Run with coverage
[coverage command]
```

### Test Conventions

- Test files located: [same directory / separate tests/ directory]
- Naming: `*.test.js`, `test_*.py`, etc.
- Coverage target: [80%+ / specific requirements]

---

## Build & Deployment

### Local Development

```bash
# Start dev server
[dev command]

# Build for production
[build command]

# Run linter
[lint command]

# Format code
[format command]
```

### Environment Variables

*[To be filled: Required environment variables]*

**Example:**
```
DATABASE_URL=postgresql://localhost/dbname
API_KEY=your_api_key
NODE_ENV=development|production
```

### Build Process

*[To be filled: Build steps and outputs]*

### Deployment

*[To be filled: Deployment process and targets]*

---

## Common Tasks

### Adding a New Feature

1. Create feature branch: `git checkout -b feature/feature-name`
2. Implement feature with tests
3. Update documentation
4. Create PR

### Fixing a Bug

1. Create fix branch: `git checkout -b fix/bug-description`
2. Write failing test reproducing bug
3. Fix the bug
4. Verify test passes
5. Create PR

### Refactoring Code

1. Ensure tests exist and pass
2. Make incremental changes
3. Run tests after each change
4. Update documentation if APIs change

### Updating Dependencies

```bash
# Check for updates
[update check command]

# Update dependencies
[update command]

# Test after updates
[test command]
```

---

## AI Assistant Guidelines

### Critical Rules

1. **Always Read Before Editing** - Never propose changes to unread files
2. **Use Existing Patterns** - Follow established code patterns in the project
3. **Test Your Changes** - Run tests after modifications
4. **Commit Incrementally** - Make logical, atomic commits
5. **Update Documentation** - Keep docs synchronized with code

### File Reference Format

When referencing code, use: `file_path:line_number`

**Example:** "The authentication logic is in `src/auth/handler.js:45`"

### Decision-Making Framework

**Before making changes:**
1. Understand the existing code
2. Identify the minimal change needed
3. Consider edge cases and impacts
4. Check for similar patterns in the codebase
5. Ensure changes align with project conventions

**After making changes:**
1. Run tests
2. Check for unintended side effects
3. Update relevant documentation
4. Commit with clear message

### When to Ask for Clarification

- Requirements are ambiguous
- Multiple valid approaches exist
- Changes could impact multiple systems
- Security implications are present
- Breaking changes might be needed

### Tools and Workflows

**Prefer specialized tools:**
- `Read` for viewing files (not `cat`)
- `Edit` for modifying files (not `sed`)
- `Write` for creating new files (not `echo >`)
- `Grep` for searching content (not `grep` command)
- `Glob` for finding files (not `find` command)

**Use Task agent for:**
- Exploring unknown codebases
- Multi-step research tasks
- Complex code searches

### Security Considerations

- Never commit secrets or credentials
- Validate user input at boundaries
- Use parameterized queries for databases
- Sanitize output to prevent XSS
- Follow OWASP Top 10 guidelines
- Use secure dependencies (check for vulnerabilities)

### Performance Guidelines

- Avoid premature optimization
- Profile before optimizing
- Consider time/space tradeoffs
- Use appropriate data structures
- Cache expensive operations when beneficial

---

## Troubleshooting

### Common Issues

*[To be filled: Project-specific common issues and solutions]*

**Example:**

#### Issue: [Problem description]
**Symptoms:** [How it manifests]
**Cause:** [Root cause]
**Solution:** [How to fix]

### Debug Workflows

*[To be filled: Debugging approaches]*

1. Check logs: [log location]
2. Run in debug mode: [debug command]
3. Use debugger: [debugger setup]

### Getting Help

- **Documentation:** [Link to main docs]
- **Issue Tracker:** [Link to issues]
- **Team Contact:** [Communication channels]

---

## Maintenance

### Updating This File

This file should be updated when:
- Project structure changes significantly
- New development workflows are established
- Tech stack is modified
- Important conventions are introduced or changed
- New common issues are discovered

**Last Review:** 2026-01-19
**Next Review:** [Schedule regular updates]

### Version History

- **2026-01-19** - Initial creation for new repository

---

## Additional Resources

*[To be filled: Links to relevant documentation]*

- [Official framework documentation]
- [API documentation]
- [Team wiki]
- [Architecture diagrams]

---

## Quick Reference

### Essential Commands

```bash
# Development
[dev command]           # Start dev server
[test command]          # Run tests
[lint command]          # Run linter
[format command]        # Format code

# Git
git checkout -b feature/name  # New feature branch
git add .                     # Stage changes
git commit -m "message"       # Commit
git push -u origin branch     # Push branch

# Build
[build command]         # Production build
[check command]         # Run checks
```

### File Locations

- Main entry: [file path]
- Configuration: [config path]
- Tests: [test directory]
- Documentation: [docs directory]

---

**Remember:** This document is a living guide. As the AI assistant working on this project, help keep it updated by adding insights you discover during development. When you learn something valuable about the codebase that would help future AI assistants, add it here.
