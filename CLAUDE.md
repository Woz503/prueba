# CLAUDE.md - AI Assistant Guide

**Repository:** Woz503/prueba
**Last Updated:** 2025-12-02
**Status:** Initial Setup / Empty Repository

---

## 📋 Table of Contents

1. [Repository Overview](#repository-overview)
2. [Current State](#current-state)
3. [Codebase Structure](#codebase-structure)
4. [Development Workflows](#development-workflows)
5. [Key Conventions](#key-conventions)
6. [AI Assistant Guidelines](#ai-assistant-guidelines)
7. [Git Workflow](#git-workflow)
8. [Testing Strategy](#testing-strategy)
9. [Documentation Standards](#documentation-standards)
10. [Common Tasks](#common-tasks)

---

## 🔍 Repository Overview

**Purpose:** Test/Development Repository (prueba = "test" in Spanish)

**Repository Type:** TBD (No files currently present)

**Key Technologies:** To be determined as project develops

**Development Branch:** `claude/claude-md-miopw2iuqz06fsnf-019q6oykaGYVusbcuXzbR3sV`

---

## 📊 Current State

**Status:** Empty Repository - Initial Setup Phase

The repository is currently in its initial state with:
- Git repository initialized
- No tracked files
- No commit history
- Remote configured: `http://local_proxy@127.0.0.1:48606/git/Woz503/prueba`

**Next Steps:**
- Define project purpose and scope
- Set up initial project structure
- Add configuration files (.gitignore, README.md, etc.)
- Establish development workflow
- Add initial codebase

---

## 🏗️ Codebase Structure

**Current Structure:**
```
prueba/
├── .git/          # Git repository data
└── CLAUDE.md      # This file
```

**Planned Structure:** (Update as project develops)
```
prueba/
├── .git/
├── .gitignore
├── README.md
├── CLAUDE.md
├── src/           # Source code
├── tests/         # Test files
├── docs/          # Documentation
└── [config files] # Project-specific configuration
```

### Key Directories (To be updated)

- **`src/`**: Main source code directory
- **`tests/`**: Test files and test utilities
- **`docs/`**: Additional documentation
- **`config/`**: Configuration files

---

## 🔄 Development Workflows

### Standard Development Flow

1. **Feature Development:**
   - Create/checkout feature branch (prefix: `claude/`)
   - Implement changes
   - Test thoroughly
   - Commit with descriptive messages
   - Push to feature branch
   - Create pull request (if applicable)

2. **Bug Fixes:**
   - Identify and reproduce the bug
   - Create fix on appropriate branch
   - Add tests to prevent regression
   - Commit and push

3. **Documentation Updates:**
   - Update relevant documentation files
   - Ensure consistency across docs
   - Commit documentation changes separately

### Branch Naming Convention

- Feature branches: `claude/feature-name-<session-id>`
- Bug fix branches: `claude/fix-issue-name-<session-id>`
- Documentation: `claude/docs-<session-id>`

**Current Branch:** `claude/claude-md-miopw2iuqz06fsnf-019q6oykaGYVusbcuXzbR3sV`

---

## 📐 Key Conventions

### Code Style (To be defined)

Once the project language is determined, update this section with:
- Language-specific style guide
- Linting rules
- Formatting conventions
- Naming conventions

### File Organization

- **Naming:** Use clear, descriptive names
- **Structure:** Group related files together
- **Modularity:** Keep files focused and single-purpose
- **Documentation:** Comment complex logic, not obvious code

### Commit Messages

Follow conventional commit format:
```
<type>: <description>

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat: add user authentication system
fix: resolve null pointer in login handler
docs: update API documentation
```

---

## 🤖 AI Assistant Guidelines

### When Working on This Repository

1. **Always Check Current State First**
   - Read relevant files before making changes
   - Understand existing patterns and conventions
   - Check for related code or documentation

2. **Follow Established Patterns**
   - Match existing code style
   - Use consistent naming conventions
   - Follow project-specific patterns

3. **Be Precise and Minimal**
   - Make only requested changes
   - Avoid over-engineering
   - Don't add unnecessary features or refactoring
   - Keep solutions simple and focused

4. **Verify Changes**
   - Test changes when possible
   - Check for unintended side effects
   - Ensure documentation is updated

5. **Security Considerations**
   - Never commit secrets or credentials
   - Validate external inputs
   - Follow security best practices
   - Avoid common vulnerabilities (XSS, SQL injection, etc.)

### Code Review Checklist

- [ ] Changes match the requested functionality
- [ ] Code follows project conventions
- [ ] No security vulnerabilities introduced
- [ ] Documentation updated if needed
- [ ] Tests added/updated if applicable
- [ ] Commit messages are clear and descriptive
- [ ] No unnecessary changes or refactoring

### Common Pitfalls to Avoid

1. **Don't** make changes to files you haven't read
2. **Don't** add features beyond what was requested
3. **Don't** create unnecessary abstractions
4. **Don't** add comments to unchanged code
5. **Don't** include credentials or secrets
6. **Don't** make backwards-compatibility hacks for unused code
7. **Don't** guess at implementation details - ask if unclear

---

## 🔧 Git Workflow

### Remote Configuration

- **Remote URL:** `http://local_proxy@127.0.0.1:48606/git/Woz503/prueba`
- **Default Remote:** origin

### Push Guidelines

```bash
# Always use -u flag for first push on new branch
git push -u origin <branch-name>

# Branch must start with 'claude/' and match session ID
# Push failures (403) indicate branch naming issues
```

### Retry Policy

For network failures (fetch/pull/push):
- Retry up to 4 times
- Use exponential backoff: 2s, 4s, 8s, 16s
- Log each retry attempt

### Common Git Commands

```bash
# Check status
git status

# Stage changes
git add <files>

# Commit with message
git commit -m "type: description"

# Push to remote
git push -u origin <branch-name>

# Fetch specific branch
git fetch origin <branch-name>

# View commit history
git log --oneline -20
```

---

## 🧪 Testing Strategy

**To be defined once project language/framework is determined.**

Typical testing strategy should include:
- Unit tests for individual functions/classes
- Integration tests for component interactions
- End-to-end tests for critical user flows
- Test coverage goals (e.g., >80%)

### Running Tests

```bash
# Commands to be added once testing framework is set up
# Example: npm test, pytest, cargo test, etc.
```

---

## 📚 Documentation Standards

### Required Documentation

1. **README.md**: Project overview, setup instructions, basic usage
2. **CLAUDE.md**: This file - AI assistant guide
3. **API Documentation**: For any public APIs or interfaces
4. **Inline Comments**: For complex logic only

### Documentation Guidelines

- **Be Concise**: Clear and to the point
- **Be Current**: Update docs when code changes
- **Be Helpful**: Include examples and use cases
- **Be Honest**: Document limitations and known issues

### Comment Style

```
// Good: Explain WHY, not WHAT
// Using binary search here because dataset can be >1M records

// Bad: Explain obvious code
// Loop through array
```

---

## ⚡ Common Tasks

### Setting Up the Project

```bash
# Clone repository
git clone http://local_proxy@127.0.0.1:48606/git/Woz503/prueba
cd prueba

# Checkout development branch
git checkout claude/claude-md-miopw2iuqz06fsnf-019q6oykaGYVusbcuXzbR3sV
```

### Adding New Files

1. Create the file in appropriate directory
2. Add to git: `git add <file>`
3. Commit: `git commit -m "feat: add <description>"`
4. Push: `git push -u origin <branch-name>`

### Updating This Document

1. Read current CLAUDE.md
2. Make necessary updates
3. Update "Last Updated" date at top
4. Commit: `git commit -m "docs: update CLAUDE.md"`
5. Push changes

---

## 🎯 Project-Specific Notes

### Current Focus

This repository is in its initial setup phase. Primary focus areas:

1. **Define Project Purpose**: Determine what this repository will contain
2. **Set Up Structure**: Establish directory structure and configuration
3. **Add Initial Files**: Create README, .gitignore, and base files
4. **Document Conventions**: Update this file as conventions are established

### Future Considerations

- Choose primary programming language(s)
- Select testing framework
- Define CI/CD pipeline (if needed)
- Establish code review process
- Set up issue/PR templates (if applicable)

---

## 📝 Changelog

### 2025-12-02 - Initial Creation
- Created CLAUDE.md with comprehensive template
- Documented empty repository state
- Established structure for future updates
- Added AI assistant guidelines and conventions

---

## 🔗 Additional Resources

- **Git Best Practices**: Follow conventional commit messages
- **Security**: OWASP Top 10, secure coding guidelines
- **Code Quality**: Keep it simple, readable, and maintainable

---

## ✅ Quick Reference for AI Assistants

**Before Making Changes:**
1. ✓ Read the relevant files
2. ✓ Understand the existing patterns
3. ✓ Check CLAUDE.md for conventions

**While Making Changes:**
1. ✓ Follow established conventions
2. ✓ Keep changes minimal and focused
3. ✓ Test when possible

**After Making Changes:**
1. ✓ Update documentation if needed
2. ✓ Write clear commit messages
3. ✓ Push to correct branch

**Remember:**
- Make only requested changes
- Don't over-engineer
- Security first
- When in doubt, ask

---

*This document should be updated regularly as the project evolves. All developers and AI assistants should keep it current and comprehensive.*
