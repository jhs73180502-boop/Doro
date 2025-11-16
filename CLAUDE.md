# CLAUDE.md - AI Assistant Guide for Doro Repository

**Last Updated:** 2025-11-16
**Repository:** Doro
**Status:** Early Stage / Bootstrap Phase

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Technology Stack](#technology-stack)
4. [Development Workflow](#development-workflow)
5. [Git Conventions](#git-conventions)
6. [Code Style & Standards](#code-style--standards)
7. [Testing Guidelines](#testing-guidelines)
8. [Documentation Standards](#documentation-standards)
9. [AI Assistant Guidelines](#ai-assistant-guidelines)
10. [Troubleshooting](#troubleshooting)

---

## Project Overview

### Current State

Doro is a **nascent repository** in the bootstrap phase. As of the last update, the repository contains:

- **Total Commits:** 1 (initial commit: "첫 번째 커밋" by Doro <jhs73180@naver.com>)
- **Files:** README.md only
- **Source Code:** None yet
- **Dependencies:** None yet
- **Build System:** Not yet configured

### Project Goals

*To be defined as the project develops*

### Key Stakeholders

- **Original Author:** Doro (jhs73180@naver.com)
- **Development Environment:** Korean locale, Windows-based (inferred from CRLF line endings)

---

## Repository Structure

### Current Directory Layout

```
/home/user/Doro/
├── .git/                 # Git version control
├── README.md             # Project readme (UTF-16LE encoded)
└── CLAUDE.md             # This file - AI assistant guide
```

### Recommended Future Structure

As the project grows, consider organizing with this structure:

```
/home/user/Doro/
├── .git/
├── .github/              # GitHub workflows, issue templates
│   └── workflows/        # CI/CD pipelines
├── src/                  # Source code
│   ├── components/       # UI components (if web app)
│   ├── utils/            # Utility functions
│   ├── services/         # Business logic/services
│   └── index.js/ts       # Entry point
├── tests/                # Test files
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── docs/                 # Additional documentation
├── scripts/              # Build/deployment scripts
├── public/               # Static assets (if web app)
├── .gitignore            # Git ignore patterns
├── package.json          # Node.js dependencies (if applicable)
├── tsconfig.json         # TypeScript config (if applicable)
├── README.md             # Project overview and setup
├── CLAUDE.md             # This file
├── CHANGELOG.md          # Version history
└── LICENSE               # Project license
```

---

## Technology Stack

### Current Stack

**Not yet determined.** The repository has no code or configuration files.

### Recommendations for Stack Selection

When choosing a technology stack, consider:

1. **Frontend Framework:** React, Vue, Svelte, or vanilla JavaScript
2. **Backend Framework:** Node.js (Express, Fastify), Python (Django, FastAPI), Go, Rust
3. **Database:** PostgreSQL, MongoDB, SQLite, MySQL
4. **Build Tools:** Vite, Webpack, esbuild, Rollup
5. **Package Manager:** npm, yarn, pnpm, bun
6. **TypeScript:** Strongly recommended for type safety
7. **Testing:** Jest, Vitest, Pytest, Go test, etc.
8. **Linting:** ESLint, Prettier, Pylint, golangci-lint

### Once Stack is Chosen

Update this section with:
- Specific versions of languages and frameworks
- Installation instructions
- Development server setup
- Build commands
- Deployment process

---

## Development Workflow

### Branch Strategy

**Current Branch:** `claude/claude-md-mi1pzztbx6frkf9o-01BxLKEuyLTEA8q2GM6YaFuy`

#### Branch Naming Conventions

1. **Main Branch:** `main` (production-ready code)
2. **Claude Code Branches:** `claude/claude-md-<session-id>-<unique-id>`
   - Auto-generated for Claude Code sessions
   - Should be merged to main after review
3. **Feature Branches:** `feature/<feature-name>`
4. **Bug Fixes:** `fix/<bug-description>`
5. **Hotfixes:** `hotfix/<issue-number>`
6. **Experimental:** `experimental/<experiment-name>`

#### Workflow Steps

1. **Create/Checkout Branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Changes & Commit:**
   ```bash
   git add .
   git commit -m "Descriptive commit message"
   ```

3. **Push to Remote:**
   ```bash
   git push -u origin feature/your-feature-name
   ```

4. **Create Pull Request:** (when GitHub workflows are set up)

5. **Merge After Review:** Merge to main branch

### Local Development Setup

*To be added when project stack is determined*

```bash
# Example for Node.js project:
# 1. Clone repository
git clone <repository-url>
cd Doro

# 2. Install dependencies
npm install

# 3. Run development server
npm run dev

# 4. Run tests
npm test
```

---

## Git Conventions

### Commit Messages

Follow the **Conventional Commits** specification:

```
<type>(<scope>): <subject>

<body>

<footer>
```

#### Types

- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Code formatting (no logic change)
- `refactor:` Code restructuring
- `test:` Adding/updating tests
- `chore:` Maintenance tasks
- `perf:` Performance improvements
- `ci:` CI/CD changes

#### Examples

```
feat(auth): add user login functionality

Implements JWT-based authentication with refresh tokens.
Includes password hashing with bcrypt.

Closes #123
```

```
fix(ui): correct button alignment on mobile devices

Buttons were overlapping on screens < 768px.
Updated flexbox layout to fix the issue.
```

### Git Configuration

The repository uses **SSH GPG signing** for commits:

```bash
# Signing is configured with:
git config gpg.format ssh
git config user.signingkey /home/claude/.ssh/commit_signing_key.pub
```

### File Encoding & Line Endings

**Important:** Current README.md has unusual encoding:

- **Encoding:** UTF-16LE (should be UTF-8)
- **Line Endings:** CRLF (should be LF for cross-platform compatibility)

**Recommended:** All text files should use:
- **Encoding:** UTF-8
- **Line Endings:** LF (Unix-style)

Configure in `.gitattributes`:

```
* text=auto eol=lf
*.{cmd,bat} text eol=crlf
```

---

## Code Style & Standards

### General Principles

1. **Consistency:** Follow existing patterns in the codebase
2. **Clarity:** Write self-documenting code with clear variable/function names
3. **Simplicity:** Prefer simple solutions over complex ones
4. **DRY:** Don't Repeat Yourself - extract reusable code
5. **YAGNI:** You Aren't Gonna Need It - avoid premature optimization

### Language-Specific Standards

#### JavaScript/TypeScript

```javascript
// Use const/let, never var
const userName = 'John';
let counter = 0;

// Use arrow functions for callbacks
array.map(item => item.value);

// Use template literals
console.log(`Hello, ${userName}!`);

// Destructuring
const { name, age } = user;

// Async/await over callbacks
async function fetchData() {
  const result = await api.getData();
  return result;
}
```

**Recommended Linting:**
- ESLint with Airbnb or Standard config
- Prettier for formatting

#### Python

```python
# Follow PEP 8
# Use snake_case for variables/functions
user_name = "John"

# Use docstrings
def calculate_total(items):
    """
    Calculate total price of items.

    Args:
        items (list): List of item dictionaries

    Returns:
        float: Total price
    """
    return sum(item['price'] for item in items)

# Type hints
def greet(name: str) -> str:
    return f"Hello, {name}!"
```

### File Naming Conventions

- **JavaScript/TypeScript:** `camelCase.js`, `PascalCase.tsx` (for components)
- **Python:** `snake_case.py`
- **CSS:** `kebab-case.css`
- **Configuration:** `lowercase.config.js`

---

## Testing Guidelines

### Testing Philosophy

- **Write tests first** when possible (TDD)
- **Test behavior, not implementation**
- **Aim for high coverage** (>80%) but focus on critical paths
- **Keep tests fast** and independent

### Test Organization

```
tests/
├── unit/           # Unit tests (isolated functions/classes)
├── integration/    # Integration tests (multiple components)
└── e2e/            # End-to-end tests (full user workflows)
```

### Test Naming

```javascript
// Describe what the test verifies
describe('UserAuthentication', () => {
  it('should return JWT token on successful login', () => {
    // Arrange
    const credentials = { email: 'test@example.com', password: 'pass123' };

    // Act
    const result = authenticateUser(credentials);

    // Assert
    expect(result).toHaveProperty('token');
  });

  it('should throw error for invalid credentials', () => {
    const invalidCredentials = { email: 'test@example.com', password: 'wrong' };
    expect(() => authenticateUser(invalidCredentials)).toThrow();
  });
});
```

### Running Tests

*To be configured:*

```bash
# Run all tests
npm test

# Run specific test file
npm test -- user.test.js

# Run with coverage
npm run test:coverage

# Watch mode
npm run test:watch
```

---

## Documentation Standards

### Code Comments

```javascript
// Use comments sparingly - prefer self-documenting code

// ❌ Bad: Obvious comment
// Increment counter by 1
counter++;

// ✅ Good: Explains WHY, not WHAT
// Cache must be cleared after 5 minutes to prevent stale data
if (Date.now() - lastCacheTime > 300000) {
  clearCache();
}

// ✅ Good: Complex algorithm explanation
/**
 * Implements binary search with O(log n) time complexity.
 * Array must be sorted in ascending order.
 *
 * @param {number[]} arr - Sorted array of numbers
 * @param {number} target - Value to find
 * @returns {number} Index of target, or -1 if not found
 */
function binarySearch(arr, target) {
  // Implementation...
}
```

### README.md Structure

```markdown
# Project Name

Brief description (1-2 sentences)

## Features

- Feature 1
- Feature 2

## Installation

Step-by-step setup instructions

## Usage

Code examples and common use cases

## API Documentation

Endpoint/function references

## Contributing

Guidelines for contributors

## License

License information
```

### Changelog

Follow [Keep a Changelog](https://keepachangelog.com/) format:

```markdown
# Changelog

## [Unreleased]

### Added
- New feature X

### Changed
- Modified behavior of Y

### Fixed
- Bug fix for Z

## [1.0.0] - 2025-11-16

### Added
- Initial release
```

---

## AI Assistant Guidelines

### When Working on This Repository

1. **Always Check Current State First**
   - Run `git status` to see current branch and changes
   - Check recent commits with `git log --oneline -10`
   - Review TODO list if one exists

2. **Use Appropriate Branch**
   - Claude Code sessions use `claude/claude-md-*` branches
   - Always verify you're on the correct branch
   - Push to the branch specified in instructions

3. **File Operations**
   - **Prefer editing** over creating new files
   - Use UTF-8 encoding for all text files
   - Use LF line endings (Unix-style)
   - Check file exists before editing with Read tool

4. **Commit Guidelines**
   - Write clear, descriptive commit messages
   - Follow Conventional Commits format
   - Use Korean or English (stay consistent with existing commits)
   - Sign commits (already configured)

5. **Testing Requirements**
   - Run tests before committing (when test suite exists)
   - Ensure all tests pass
   - Add tests for new features
   - Update tests when modifying functionality

6. **Security Considerations**
   - Never commit secrets (.env files, API keys, passwords)
   - Validate user inputs
   - Avoid SQL injection, XSS, command injection
   - Follow OWASP security guidelines

7. **Code Quality**
   - Follow existing code style
   - Run linters before committing
   - Keep functions small and focused
   - Extract magic numbers to constants
   - Handle errors appropriately

8. **Documentation**
   - Update README.md when adding features
   - Update this CLAUDE.md when conventions change
   - Add inline comments for complex logic
   - Keep documentation in sync with code

9. **Git Push Retry Logic**
   - If push fails due to network: retry up to 4 times
   - Use exponential backoff: 2s, 4s, 8s, 16s
   - Always push with `-u origin <branch-name>`

### Common Tasks

#### Adding a New Feature

```bash
# 1. Ensure you're on correct branch
git status

# 2. Create feature (write code)
# ...

# 3. Test locally
npm test  # or appropriate test command

# 4. Commit changes
git add .
git commit -m "feat: add [feature name]

Detailed description of what was added and why."

# 5. Push to remote
git push -u origin <branch-name>
```

#### Fixing a Bug

```bash
# 1. Identify and fix the bug
# ...

# 2. Add/update tests to cover the bug
# ...

# 3. Verify fix
npm test

# 4. Commit
git commit -m "fix: resolve [bug description]

Explanation of the issue and how it was fixed.

Fixes #issue-number"

# 5. Push
git push -u origin <branch-name>
```

#### Updating Documentation

```bash
# 1. Make documentation changes
# ...

# 2. Commit
git commit -m "docs: update [documentation type]

Description of documentation updates."

# 3. Push
git push -u origin <branch-name>
```

### Search Strategies

When exploring the codebase:

1. **Find files by pattern:**
   ```bash
   # Use Glob tool
   **/*.js          # All JavaScript files
   src/**/*.test.* # All test files in src
   ```

2. **Search code content:**
   ```bash
   # Use Grep tool with regex
   pattern: "function authenticate"
   output_mode: "content"
   ```

3. **For complex exploration:**
   - Use Task tool with subagent_type=Explore
   - Specify thoroughness: "quick", "medium", or "very thorough"

### Error Handling

When encountering errors:

1. **Read the full error message**
2. **Check relevant files** that might cause the issue
3. **Search for similar issues** in the codebase
4. **Fix the root cause**, not just symptoms
5. **Add tests** to prevent regression
6. **Document the fix** if it's non-obvious

---

## Troubleshooting

### Common Issues

#### Issue: UTF-16LE Encoding in README.md

**Problem:** README.md is encoded as UTF-16LE instead of UTF-8

**Solution:**
```bash
# Convert to UTF-8
iconv -f UTF-16LE -t UTF-8 README.md > README.utf8.md
mv README.utf8.md README.md
```

#### Issue: CRLF Line Endings

**Problem:** Windows-style line endings cause issues on Unix systems

**Solution:**
```bash
# Create .gitattributes
echo "* text=auto eol=lf" > .gitattributes

# Convert existing files
find . -type f -name "*.md" -o -name "*.js" -exec dos2unix {} \;
```

#### Issue: Git Push Fails with 403

**Problem:** Branch name doesn't match required pattern

**Solution:**
- Ensure branch starts with `claude/` and ends with session ID
- Use the exact branch name provided in instructions
- Retry with exponential backoff for network issues

#### Issue: Merge Conflicts

**Problem:** Changes conflict with main branch

**Solution:**
```bash
# Update main branch
git fetch origin main

# Rebase your branch
git rebase origin/main

# Resolve conflicts
# Edit conflicting files
git add .
git rebase --continue

# Force push (if already pushed)
git push -f origin <branch-name>
```

---

## Maintenance Checklist

### Regular Updates

- [ ] Keep dependencies updated
- [ ] Review and update documentation
- [ ] Archive or close stale issues/PRs
- [ ] Review and update this CLAUDE.md file
- [ ] Ensure all tests pass on main branch
- [ ] Check security vulnerabilities

### Before Major Releases

- [ ] Update CHANGELOG.md
- [ ] Bump version numbers
- [ ] Run full test suite
- [ ] Update documentation
- [ ] Tag release in git
- [ ] Create release notes

---

## Additional Resources

### External Documentation

*To be added as project develops:*

- API Documentation
- Deployment Guide
- Architecture Decisions (ADRs)
- Performance Benchmarks
- Security Guidelines

### Useful Commands

```bash
# View git history
git log --oneline --graph --all

# Find large files
find . -type f -size +1M

# Count lines of code
find src -name "*.js" | xargs wc -l

# Search commit messages
git log --grep="feature"

# View file history
git log -p -- path/to/file

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Stash changes
git stash save "Work in progress"
git stash pop
```

---

## Version History

- **2025-11-16:** Initial CLAUDE.md creation
  - Documented current repository state (bootstrap phase)
  - Established conventions and guidelines for future development
  - Created comprehensive guide for AI assistants

---

## Contact & Support

**Original Repository Owner:** Doro (jhs73180@naver.com)

For AI assistants: Always follow the guidelines in this document. When in doubt, ask for clarification rather than making assumptions.

---

**End of CLAUDE.md**
