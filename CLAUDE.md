# CLAUDE.md - AI Assistant Guide for test-project

> **Last Updated**: 2025-12-04
> **Repository**: hanabusa104/test-project
> **Branch Convention**: `claude/*`

This document provides comprehensive guidance for AI assistants (like Claude) working on this codebase. It covers structure, workflows, conventions, and best practices.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Development Workflow](#development-workflow)
4. [Git Conventions](#git-conventions)
5. [Code Style & Conventions](#code-style--conventions)
6. [AI Assistant Guidelines](#ai-assistant-guidelines)
7. [Common Tasks](#common-tasks)
8. [Testing Strategy](#testing-strategy)
9. [Documentation Standards](#documentation-standards)
10. [Troubleshooting](#troubleshooting)

---

## Project Overview

### Current State
- **Status**: Initial setup
- **Primary Language**: To be determined
- **Build System**: To be determined
- **Testing Framework**: To be determined

### Project Purpose
This is a test project repository used for experimentation and development.

### Key Dependencies
Currently none - this is a fresh repository.

---

## Repository Structure

```
test-project/
├── .git/                 # Git configuration and history
├── README.md            # Project README
└── CLAUDE.md           # This file - AI assistant guide
```

### Directory Conventions (to be established)

As the project grows, follow these conventions:

```
test-project/
├── src/                 # Source code
├── tests/              # Test files
├── docs/               # Documentation
├── scripts/            # Build and utility scripts
├── config/             # Configuration files
└── .github/            # GitHub workflows and templates
```

---

## Development Workflow

### Branch Strategy

**Feature Branches**: All development work should be done on feature branches following the naming convention:
- `claude/claude-md-<session-id>` - For AI assistant sessions
- `feature/<descriptive-name>` - For feature development
- `bugfix/<issue-number>-<description>` - For bug fixes
- `hotfix/<description>` - For urgent production fixes

**Main Branch**: The default branch serves as the stable baseline.

### Development Process

1. **Start Work**
   - Create or switch to appropriate feature branch
   - Ensure you're working on the correct branch before making changes

2. **Make Changes**
   - Follow code style conventions
   - Write tests for new functionality
   - Update documentation as needed

3. **Commit Work**
   - Write clear, descriptive commit messages
   - Use conventional commit format (see Git Conventions)
   - Commit related changes together

4. **Push Changes**
   - Always use: `git push -u origin <branch-name>`
   - Branch must start with `claude/` for AI assistant sessions
   - Retry on network failures (exponential backoff: 2s, 4s, 8s, 16s)

5. **Create Pull Request**
   - Provide clear title and description
   - Reference related issues
   - Ensure all checks pass

---

## Git Conventions

### Commit Message Format

Use conventional commits format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements

**Examples:**
```bash
feat(auth): add user authentication system

Implements JWT-based authentication with refresh tokens.
Includes login, logout, and token refresh endpoints.

Closes #123

---

fix(api): resolve null pointer in user lookup

Adds null check before accessing user.profile to prevent
crashes when profile data is missing.

---

docs: update CLAUDE.md with new conventions
```

### Git Operations Best Practices

**Pushing:**
- Always use full command: `git push -u origin <branch-name>`
- Branch names for AI sessions MUST start with `claude/`
- Retry network failures up to 4 times with exponential backoff

**Fetching/Pulling:**
- Fetch specific branches: `git fetch origin <branch-name>`
- Pull with: `git pull origin <branch-name>`
- Retry network failures up to 4 times with exponential backoff

**Safety Rules:**
- ⛔ NEVER update git config without permission
- ⛔ NEVER use destructive commands (force push, hard reset) without explicit approval
- ⛔ NEVER skip hooks (--no-verify) without explicit approval
- ⛔ NEVER force push to main/master
- ⚠️ Avoid `git commit --amend` unless explicitly requested

---

## Code Style & Conventions

### General Principles

1. **Clarity over Cleverness**: Write code that's easy to understand
2. **Consistency**: Follow existing patterns in the codebase
3. **Simplicity**: Avoid over-engineering
4. **Documentation**: Comment complex logic, not obvious code

### Naming Conventions

- **Files**: Use lowercase with hyphens (kebab-case) for cross-platform compatibility
- **Functions**: Use descriptive names that indicate purpose
- **Variables**: Use meaningful names, avoid single letters except for loops
- **Constants**: Use UPPER_SNAKE_CASE

### Code Organization

- Keep files focused on a single responsibility
- Extract reusable logic into separate modules
- Limit function length to ~50 lines when possible
- Group related functionality together

---

## AI Assistant Guidelines

### Core Principles

1. **Read Before Writing**: Always read files before modifying them
2. **Understand Context**: Review surrounding code to maintain consistency
3. **Minimal Changes**: Only change what's necessary for the task
4. **No Over-Engineering**: Avoid adding unrequested features
5. **Security First**: Watch for vulnerabilities (injection, XSS, etc.)

### Task Planning

Use TodoWrite tool for:
- Multi-step tasks (3+ steps)
- Complex implementations
- User-provided task lists
- Tracking progress on lengthy work

**Don't use TodoWrite for:**
- Single, straightforward tasks
- Trivial operations
- Purely conversational exchanges

### Tool Usage Best Practices

**File Operations:**
- Use `Read` tool to view files (not `cat`)
- Use `Edit` tool to modify files (not `sed/awk`)
- Use `Write` tool for new files (not `echo >`)
- Use `Grep` for searching content (not bash `grep`)
- Use `Glob` for finding files (not `find`)

**Parallel Execution:**
- Run independent commands in parallel when possible
- Use single message with multiple tool calls
- Chain dependent commands with `&&`

**Git Operations:**
- Commit only when explicitly requested
- Follow commit message conventions
- Review changes with `git status` and `git diff` before committing
- Never skip pre-commit hooks without permission

### Communication Style

- **Concise**: Keep responses short and to the point
- **No Emojis**: Unless explicitly requested by user
- **Technical**: Focus on facts and accuracy
- **Direct**: Output text directly, not through bash echo
- **Markdown**: Use GitHub-flavored markdown for formatting

### Code Quality Checks

Before completing work:
- ✓ Code follows project conventions
- ✓ No security vulnerabilities introduced
- ✓ Existing tests still pass
- ✓ New functionality has tests (if applicable)
- ✓ Documentation updated (if applicable)
- ✓ No unnecessary changes made

---

## Common Tasks

### Adding New Features

1. Create feature branch: `git checkout -b feature/<name>`
2. Plan implementation with TodoWrite (if complex)
3. Write tests first (TDD approach)
4. Implement feature incrementally
5. Ensure all tests pass
6. Update documentation
7. Commit with clear message
8. Push and create PR

### Fixing Bugs

1. Create bugfix branch: `git checkout -b bugfix/<issue>-<description>`
2. Reproduce the bug
3. Write test that fails due to bug
4. Fix the bug
5. Verify test now passes
6. Check no regressions in other tests
7. Commit and push

### Refactoring Code

1. Ensure comprehensive test coverage exists
2. Make small, incremental changes
3. Run tests after each change
4. Verify no behavioral changes
5. Update documentation if needed
6. Commit with `refactor:` prefix

### Updating Dependencies

1. Review changelog for breaking changes
2. Update dependency version
3. Run test suite
4. Fix any compatibility issues
5. Update documentation if API changed
6. Commit with `chore(deps):` prefix

---

## Testing Strategy

### Test Organization

```
tests/
├── unit/           # Unit tests
├── integration/    # Integration tests
├── e2e/           # End-to-end tests
└── fixtures/      # Test data and mocks
```

### Testing Principles

- **Write Tests First**: TDD when possible
- **Test Behavior**: Not implementation details
- **Isolation**: Tests should not depend on each other
- **Fast Feedback**: Keep unit tests fast
- **Clear Names**: Test names should describe what they verify

### Running Tests

```bash
# Run all tests
npm test  # or appropriate command for the project

# Run specific test file
npm test path/to/test.js

# Run tests in watch mode
npm test -- --watch
```

---

## Documentation Standards

### Code Documentation

- **Functions**: Document complex logic, parameters, and return values
- **Classes**: Document purpose and usage
- **Modules**: Include overview at top of file
- **APIs**: Document endpoints, parameters, responses

### README Updates

Keep README.md current with:
- Setup instructions
- Basic usage examples
- Configuration options
- Contribution guidelines

### CLAUDE.md Maintenance

Update this file when:
- Adding new conventions
- Changing workflows
- Introducing new tools
- Discovering common issues

---

## Troubleshooting

### Git Issues

**Problem**: Push fails with 403 error
**Solution**: Ensure branch name starts with `claude/` and ends with matching session ID

**Problem**: Network timeout during push/pull
**Solution**: Commands automatically retry with exponential backoff (up to 4 times)

**Problem**: Merge conflicts
**Solution**:
1. Pull latest changes: `git pull origin <branch>`
2. Resolve conflicts manually
3. Add resolved files: `git add <files>`
4. Commit: `git commit -m "resolve merge conflicts"`

### Common Errors

**Problem**: Tests failing after changes
**Solution**:
1. Run tests locally to identify issue
2. Check if new code breaks existing functionality
3. Review test output for specific failures
4. Fix issues and re-run tests

**Problem**: Build errors
**Solution**:
1. Check error messages for specific issues
2. Verify all dependencies installed
3. Clear build cache if applicable
4. Check for syntax errors in recent changes

---

## Additional Resources

### Useful Commands

```bash
# Check current branch
git branch --show-current

# View file history
git log --follow -- path/to/file

# See what changed in last commit
git show HEAD

# Interactive staging
git add -p

# Search commit messages
git log --grep="search term"

# Find who changed a line
git blame path/to/file
```

### External Links

- [Conventional Commits](https://www.conventionalcommits.org/)
- [Git Best Practices](https://git-scm.com/book/en/v2)
- [Semantic Versioning](https://semver.org/)

---

## Changelog

### 2025-12-04
- Initial creation of CLAUDE.md
- Established repository structure guidelines
- Documented git conventions and workflows
- Added AI assistant guidelines

---

**Note**: This is a living document. Update it as the project evolves and new conventions are established.
