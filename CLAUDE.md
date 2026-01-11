# CLAUDE.md - AI Assistant Guide

This document provides comprehensive guidance for AI assistants (like Claude) working on this codebase. It covers repository structure, development workflows, conventions, and best practices.

## Repository Overview

**Repository**: athbm770-UTH/770
**Current Status**: Fresh repository, ready for initial development
**Primary Branch**: TBD (to be established)
**Development Branch Pattern**: `claude/claude-md-*` for AI assistant work

## Table of Contents

1. [Repository Structure](#repository-structure)
2. [Development Workflow](#development-workflow)
3. [Git Conventions](#git-conventions)
4. [Code Style & Standards](#code-style--standards)
5. [Testing Strategy](#testing-strategy)
6. [Documentation Standards](#documentation-standards)
7. [AI Assistant Guidelines](#ai-assistant-guidelines)
8. [Common Patterns](#common-patterns)

---

## Repository Structure

### Expected Directory Layout

As the project develops, maintain this structure:

```
/
├── src/                  # Source code
│   ├── components/       # Reusable components
│   ├── services/         # Business logic and services
│   ├── utils/           # Utility functions
│   ├── types/           # Type definitions
│   └── config/          # Configuration files
├── tests/               # Test files
│   ├── unit/           # Unit tests
│   ├── integration/    # Integration tests
│   └── e2e/            # End-to-end tests
├── docs/               # Documentation
├── scripts/            # Build and utility scripts
├── public/             # Static assets (if applicable)
└── [config files]      # Root-level configuration

```

### Key Files to Maintain

- `README.md` - Project overview and getting started guide
- `CHANGELOG.md` - Version history and notable changes
- `CONTRIBUTING.md` - Contribution guidelines
- `package.json` / `requirements.txt` / etc. - Dependencies
- `.gitignore` - Files to exclude from version control
- `CLAUDE.md` - This file (AI assistant guide)

---

## Development Workflow

### 1. Starting New Work

```bash
# Ensure you're on the correct branch
git status

# Fetch latest changes
git fetch origin

# Pull latest if needed
git pull origin <branch-name>
```

### 2. Making Changes

- **Read before modifying**: Always read files before making changes
- **Understand context**: Review related files to understand the bigger picture
- **Plan complex tasks**: Use TodoWrite tool for multi-step tasks
- **Test as you go**: Verify changes work before moving to next task

### 3. Committing Changes

Follow the [Git Conventions](#git-conventions) section below.

### 4. Pushing Changes

```bash
# Push to feature branch
git push -u origin <branch-name>

# Retry on network failures (up to 4 times with exponential backoff)
```

### 5. Creating Pull Requests

- Summarize all changes (not just the last commit)
- Include test plan
- Reference related issues
- Use `gh pr create` command

---

## Git Conventions

### Branch Naming

- **Feature branches**: `feature/<description>`
- **Bug fixes**: `fix/<issue-description>`
- **AI assistant branches**: `claude/claude-md-<session-id>`
- **Hotfixes**: `hotfix/<description>`
- **Experimental**: `experiment/<description>`

### Commit Messages

Follow the conventional commits format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements

**Examples**:
```
feat(auth): add JWT authentication
fix(api): resolve null pointer in user service
docs(readme): update installation instructions
```

### Commit Best Practices

- Focus on "why" rather than "what"
- Keep commits atomic and focused
- Don't commit secrets or sensitive data
- Run tests before committing
- Use present tense ("add feature" not "added feature")

### Push Requirements

- Always use: `git push -u origin <branch-name>`
- Branch names must start with `claude/` for AI assistant work
- Retry on network failures (2s, 4s, 8s, 16s exponential backoff)
- Never force push to main/master without explicit permission

---

## Code Style & Standards

### General Principles

1. **Simplicity over cleverness**: Write clear, readable code
2. **Avoid over-engineering**: Only add what's needed now
3. **No premature optimization**: Optimize when necessary
4. **No premature abstraction**: Don't create abstractions for single use cases
5. **Security first**: Prevent OWASP top 10 vulnerabilities

### Code Organization

- **One responsibility per function/class**
- **Keep functions small and focused**
- **Use descriptive names**: `getUserById` not `get`
- **Group related code together**
- **Minimize nesting depth** (max 3-4 levels)

### Comments and Documentation

- **Comment the "why", not the "what"**
- Only add comments where logic isn't self-evident
- Keep comments up-to-date with code changes
- Use JSDoc/docstrings for public APIs
- Don't add comments to code you didn't change

### Security Guidelines

**Always validate at system boundaries**:
- User input
- External API responses
- File uploads
- Database queries

**Prevent common vulnerabilities**:
- SQL Injection: Use parameterized queries
- XSS: Sanitize user input, escape output
- CSRF: Use tokens for state-changing operations
- Command Injection: Avoid shell execution with user input
- Path Traversal: Validate file paths

**Don't add unnecessary security measures**:
- Trust internal code and framework guarantees
- Only validate where it matters
- Avoid security theater

---

## Testing Strategy

### Test Organization

```
tests/
├── unit/           # Fast, isolated tests
├── integration/    # Tests for component interaction
└── e2e/           # End-to-end user flow tests
```

### Testing Principles

1. **Test behavior, not implementation**
2. **Write tests that document intent**
3. **Keep tests simple and readable**
4. **One assertion per test (when possible)**
5. **Use descriptive test names**

### Test Naming

```javascript
// Pattern: describe what, test expected behavior
describe('UserService', () => {
  it('should return user when valid ID is provided', () => {
    // test code
  });

  it('should throw error when user not found', () => {
    // test code
  });
});
```

### When to Run Tests

- Before committing changes
- After fixing bugs
- After adding new features
- Before creating pull requests

---

## Documentation Standards

### README.md Structure

```markdown
# Project Name

Brief description

## Features
## Installation
## Usage
## Configuration
## Development
## Testing
## Contributing
## License
```

### Code Documentation

- **Public APIs**: Always document
- **Complex logic**: Add explanatory comments
- **Type definitions**: Document parameters and returns
- **Configuration**: Explain options and defaults

### Keeping Docs Updated

- Update docs when changing functionality
- Remove docs for deleted features
- Keep examples working and tested
- Link to related documentation

---

## AI Assistant Guidelines

### Before Making Changes

1. **Read the relevant files first**
2. **Understand the existing patterns**
3. **Check for related code** (search for similar implementations)
4. **Plan complex changes** (use TodoWrite tool)

### During Development

1. **Stay focused on the request**
   - Don't add unrequested features
   - Don't refactor unrelated code
   - Don't add extra error handling for impossible scenarios

2. **Use appropriate tools**
   - Read: For viewing file contents
   - Edit: For modifying existing files
   - Write: For creating new files (only when necessary)
   - Grep: For searching code
   - Glob: For finding files
   - Task: For complex multi-step operations

3. **Maintain context**
   - Keep track of changes made
   - Update todos as you progress
   - Mark tasks complete immediately after finishing

### Code References

When referencing code, use the format: `file_path:line_number`

Example: "The authentication logic is in `src/auth/service.ts:45`"

### Communication Style

- Be concise and clear
- No emojis unless requested
- Focus on facts and solutions
- Use markdown for formatting
- Output text directly (don't use echo/printf)

### Task Management

**Use TodoWrite for**:
- Tasks with 3+ steps
- Complex implementations
- Multiple related changes
- User-provided task lists

**Don't use TodoWrite for**:
- Single trivial tasks
- Simple one-step operations
- Purely informational queries

### Error Handling

When errors occur:
1. Read the error message carefully
2. Check relevant files/config
3. Fix the root cause
4. Verify the fix works
5. Don't mark tasks complete if errors remain

---

## Common Patterns

### Adding a New Feature

```bash
# 1. Plan the work
Use TodoWrite to break down tasks

# 2. Research existing code
Use Grep/Glob to find similar patterns

# 3. Read relevant files
Use Read tool on files you'll modify

# 4. Implement incrementally
Make small, tested changes

# 5. Test thoroughly
Run tests and verify functionality

# 6. Commit and push
Follow git conventions
```

### Fixing a Bug

```bash
# 1. Reproduce the issue
Understand the problem fully

# 2. Locate the bug
Use Grep to search for relevant code

# 3. Read surrounding context
Understand why the bug exists

# 4. Fix the root cause
Don't just treat symptoms

# 5. Add tests
Prevent regression

# 6. Verify the fix
Test the specific scenario
```

### Refactoring Code

```bash
# 1. Understand current behavior
Read and analyze existing code

# 2. Ensure tests exist
Add tests if missing

# 3. Make incremental changes
Small, verifiable steps

# 4. Run tests after each change
Ensure nothing breaks

# 5. Update documentation
Keep docs in sync with code
```

### Code Review Checklist

Before committing:
- [ ] Code follows project style
- [ ] No security vulnerabilities introduced
- [ ] Tests pass
- [ ] Documentation updated
- [ ] No unnecessary changes
- [ ] Commit message is clear
- [ ] No secrets or sensitive data
- [ ] Error handling is appropriate
- [ ] Code is readable and maintainable

---

## Project-Specific Notes

### Technology Stack

*(To be updated as stack is determined)*

### Build Commands

*(To be updated when build system is configured)*

```bash
# Install dependencies
[command TBD]

# Run development server
[command TBD]

# Run tests
[command TBD]

# Build for production
[command TBD]

# Lint code
[command TBD]
```

### Environment Variables

*(To be documented as needed)*

### API Endpoints

*(To be documented as developed)*

### Database Schema

*(To be documented if applicable)*

---

## Troubleshooting

### Common Issues

*(To be populated based on recurring issues)*

### Debug Strategies

1. **Check logs**: Look for error messages
2. **Verify environment**: Ensure correct configuration
3. **Test in isolation**: Narrow down the problem
4. **Use debugging tools**: Leverage available tools
5. **Search codebase**: Look for similar patterns

### Getting Help

- Check project documentation
- Search existing issues
- Review test files for usage examples
- Ask for clarification when requirements are unclear

---

## Changelog

### 2026-01-11
- Initial CLAUDE.md created
- Established basic structure and guidelines
- Added comprehensive AI assistant guidelines

---

## License

*(To be determined)*

---

**Last Updated**: 2026-01-11
**Maintained By**: AI Assistants working on this repository
**Review Frequency**: Update when conventions change or new patterns emerge
