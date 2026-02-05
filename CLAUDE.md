# CLAUDE.md - AI Assistant Guidelines for Cloud Repository

This document provides essential context and guidelines for AI assistants working with this codebase.

## Project Overview

**Repository:** cloud
**Owner:** tspooren
**Purpose:** Cloud infrastructure and services project

> Note: This is a newly initialized repository. Update this section as the project scope and features are defined.

## Repository Structure

```
cloud/
├── CLAUDE.md           # AI assistant guidelines (this file)
├── README.md           # Project documentation (to be created)
├── src/                # Source code (to be created)
├── tests/              # Test files (to be created)
├── docs/               # Documentation (to be created)
└── config/             # Configuration files (to be created)
```

*Update this structure as the project evolves.*

## Development Setup

### Prerequisites

- Git
- [Add language-specific requirements as needed]

### Getting Started

```bash
# Clone the repository
git clone <repository-url>
cd cloud

# Install dependencies (update based on project type)
# npm install / pip install -r requirements.txt / etc.
```

## Code Style and Conventions

### General Guidelines

1. **Naming Conventions**
   - Use descriptive, meaningful names
   - Follow language-specific naming conventions (camelCase, snake_case, etc.)
   - Avoid abbreviations unless widely understood

2. **File Organization**
   - Keep files focused on a single responsibility
   - Group related functionality together
   - Use clear, descriptive file names

3. **Comments and Documentation**
   - Write self-documenting code where possible
   - Add comments for complex logic or non-obvious decisions
   - Keep documentation up to date with code changes

4. **Error Handling**
   - Handle errors gracefully
   - Provide meaningful error messages
   - Log errors appropriately for debugging

### Security Best Practices

- Never commit secrets, API keys, or credentials
- Use environment variables for sensitive configuration
- Validate all user inputs
- Follow OWASP security guidelines

## Git Workflow

### Branch Naming

- `main` or `master` - Production-ready code
- `develop` - Integration branch for features
- `feature/<description>` - New features
- `fix/<description>` - Bug fixes
- `claude/<description>-<session-id>` - AI-assisted development branches

### Commit Messages

Follow conventional commit format:

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

### Pull Requests

1. Create feature branch from `main`/`develop`
2. Make changes with clear, atomic commits
3. Push branch and create PR
4. Request review if required
5. Merge after approval

## Testing

### Test Structure

```
tests/
├── unit/           # Unit tests
├── integration/    # Integration tests
└── e2e/            # End-to-end tests
```

### Running Tests

```bash
# Add project-specific test commands here
# npm test / pytest / go test / etc.
```

### Test Guidelines

- Write tests for new functionality
- Maintain existing test coverage
- Use descriptive test names
- Follow Arrange-Act-Assert pattern

## Common Commands

```bash
# Build (update based on project)
# npm run build / make build / etc.

# Test (update based on project)
# npm test / pytest / etc.

# Lint (update based on project)
# npm run lint / flake8 / etc.

# Format (update based on project)
# npm run format / black . / etc.
```

## AI Assistant Guidelines

### When Working on This Codebase

1. **Read Before Modifying**
   - Always read existing files before making changes
   - Understand the context and purpose of code
   - Check for related files that might need updates

2. **Keep Changes Focused**
   - Make minimal, targeted changes
   - Avoid unnecessary refactoring
   - Don't add features beyond what's requested

3. **Maintain Consistency**
   - Follow existing code patterns and styles
   - Use the same libraries and approaches as existing code
   - Match the formatting of surrounding code

4. **Security Awareness**
   - Never introduce security vulnerabilities
   - Validate inputs at system boundaries
   - Be cautious with user-provided data

5. **Testing**
   - Add tests for new functionality when applicable
   - Run existing tests before committing
   - Don't break existing test coverage

6. **Documentation**
   - Update relevant documentation with changes
   - Keep CLAUDE.md current as project evolves
   - Document non-obvious decisions

### Project-Specific Notes

*Add project-specific notes, quirks, or important context here as the project develops.*

---

## Changelog

| Date | Description |
|------|-------------|
| 2026-02-05 | Initial CLAUDE.md created |

---

*This document should be updated as the project evolves to reflect current practices and structure.*
