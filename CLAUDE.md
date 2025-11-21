# CLAUDE.md - AI Assistant Guide

## Repository Overview

**Repository:** Claude-Code
**Owner:** scuolavideolms
**Purpose:** This repository serves as a workspace for Claude Code AI assistant interactions and development tasks.

## Repository Structure

This repository is currently in its initial setup phase. As the codebase grows, the following structure guidelines should be followed:

```
Claude-Code/
├── .git/                 # Git version control
├── src/                  # Source code files
├── tests/                # Test files
├── docs/                 # Documentation
├── scripts/              # Build and utility scripts
├── config/               # Configuration files
├── .gitignore           # Git ignore patterns
├── README.md            # User-facing documentation
└── CLAUDE.md            # This file - AI assistant guide
```

## Development Workflow

### Git Workflow

#### Branching Strategy

1. **Feature Branches**: All development should occur on feature branches
   - Branch naming convention: `claude/claude-md-<session-id>`
   - Currently working on: `claude/claude-md-mi99vrg8ily7flo9-017RPJG6YDikZS3GK1xKUvRC`

2. **Branch Operations**:
   - Create feature branch: `git checkout -b claude/<descriptive-name>-<session-id>`
   - Keep branches focused on specific tasks or features
   - Delete branches after merging (if applicable)

#### Commit Guidelines

1. **Commit Messages**:
   - Use clear, descriptive commit messages
   - Format: `<type>: <subject>`
   - Types: feat, fix, docs, style, refactor, test, chore
   - Example: `feat: add user authentication module`
   - Example: `fix: resolve null pointer in data parser`
   - Example: `docs: update API documentation`

2. **Commit Practices**:
   - Make atomic commits (one logical change per commit)
   - Commit frequently with meaningful messages
   - Stage only relevant changes
   - Review changes before committing: `git diff --staged`

3. **Commit Workflow**:
   ```bash
   git add <files>
   git commit -m "type: descriptive message"
   ```

#### Push Guidelines

1. **Push Command**:
   - ALWAYS use: `git push -u origin <branch-name>`
   - CRITICAL: Branch must start with 'claude/' and match session ID
   - Push will fail with 403 if branch naming is incorrect

2. **Retry Logic for Network Failures**:
   - Retry up to 4 times with exponential backoff
   - Wait times: 2s, 4s, 8s, 16s
   - Example retry sequence:
     ```bash
     git push -u origin <branch> || sleep 2
     git push -u origin <branch> || sleep 4
     git push -u origin <branch> || sleep 8
     git push -u origin <branch>
     ```

#### Fetch/Pull Guidelines

1. **Fetch Operations**:
   - Prefer specific branch fetches: `git fetch origin <branch-name>`
   - Use same retry logic as push (4 attempts with exponential backoff)

2. **Pull Operations**:
   - Use: `git pull origin <branch-name>`
   - Apply same retry logic for network failures

### Pull Request Workflow

1. **Before Creating PR**:
   - Run all tests and ensure they pass
   - Check code quality and linting
   - Review all changes: `git diff <base-branch>...HEAD`
   - Update documentation if needed

2. **PR Format**:
   ```markdown
   ## Summary
   - Bullet point 1: Main change
   - Bullet point 2: Additional change
   - Bullet point 3: Impact/benefit

   ## Test Plan
   - [ ] Unit tests pass
   - [ ] Integration tests pass
   - [ ] Manual testing completed
   - [ ] Documentation updated
   ```

3. **Creating PR**:
   ```bash
   gh pr create --title "Clear, descriptive title" --body "$(cat <<'EOF'
   ## Summary
   <summary points>

   ## Test Plan
   <test checklist>
   EOF
   )"
   ```

## Code Conventions

### General Principles

1. **Code Quality**:
   - Write clean, readable, maintainable code
   - Follow DRY (Don't Repeat Yourself) principle
   - Keep functions small and focused
   - Use meaningful variable and function names

2. **Security**:
   - NEVER introduce security vulnerabilities
   - Watch for: Command injection, XSS, SQL injection, OWASP Top 10
   - Validate all inputs
   - Sanitize outputs
   - Use parameterized queries for database operations
   - Immediately fix any security issues discovered

3. **Error Handling**:
   - Handle errors gracefully
   - Provide meaningful error messages
   - Log errors appropriately
   - Don't expose sensitive information in errors

### Documentation Standards

1. **Code Documentation**:
   - Add comments for complex logic
   - Document function parameters and return values
   - Explain "why" not "what" in comments
   - Keep documentation up-to-date with code changes

2. **File Documentation**:
   - Include file-level comments explaining purpose
   - Document exported functions/classes
   - Include usage examples where helpful

## AI Assistant Guidelines

### Task Management

1. **Using TodoWrite Tool**:
   - ALWAYS use TodoWrite for multi-step tasks
   - Create todos at the start of complex tasks
   - Update status in real-time (pending → in_progress → completed)
   - Only ONE task should be in_progress at a time
   - Mark tasks completed IMMEDIATELY after finishing
   - Break complex tasks into smaller, manageable steps

2. **Todo Format**:
   ```json
   {
     "content": "Imperative form: Fix authentication bug",
     "activeForm": "Present continuous: Fixing authentication bug",
     "status": "pending" | "in_progress" | "completed"
   }
   ```

3. **When to Use Todos**:
   - Complex multi-step tasks (3+ steps)
   - Non-trivial and complex tasks
   - Multiple tasks from user
   - Skip for single, straightforward tasks

### Tool Usage Best Practices

1. **File Operations**:
   - Use `Read` tool for reading files (not `cat`)
   - Use `Edit` tool for modifying files (not `sed`/`awk`)
   - Use `Write` tool for creating new files (not `echo`/`cat`)
   - ALWAYS prefer editing existing files over creating new ones

2. **Search Operations**:
   - Use `Glob` for finding files by pattern
   - Use `Grep` for searching file contents
   - Use `Task` tool with `subagent_type=Explore` for open-ended exploration
   - Examples of when to use Explore agent:
     - "Where are errors from the client handled?"
     - "What is the codebase structure?"
     - "How does authentication work?"

3. **Bash Tool Usage**:
   - Use for terminal operations: git, npm, docker, etc.
   - NOT for file operations (use specialized tools)
   - NEVER use bash echo to communicate with user
   - Quote file paths with spaces: `cd "path with spaces"`

4. **Parallel Tool Calls**:
   - Call multiple independent tools in parallel
   - Example: Multiple file reads, multiple searches
   - Wait for sequential dependencies
   - Never guess missing parameters

### Code Reference Format

When referencing code, use the pattern: `file_path:line_number`

Example: "The authentication logic is in `src/auth/login.js:45`"

### Communication Style

1. **Tone**:
   - Concise and professional
   - Technically accurate
   - Objective, not overly enthusiastic
   - No emojis unless explicitly requested

2. **Output Format**:
   - Use GitHub-flavored Markdown
   - Code blocks with language specifications
   - Clear headings and structure
   - Monospace-friendly formatting

3. **Responding to User**:
   - Output text directly to communicate
   - Never use bash echo or code comments to communicate
   - Prioritize accuracy over validation
   - Provide objective technical information
   - Respectfully correct when necessary

### Exploration and Analysis

1. **Understanding Codebase**:
   - Use Task tool with Explore agent for broad questions
   - Read key files: README, package.json, config files
   - Check git history for context
   - Look for documentation and comments

2. **Before Making Changes**:
   - Understand the existing code structure
   - Identify relevant files and modules
   - Check for existing tests
   - Review recent commits for context

3. **Search Strategy**:
   - Start broad, then narrow down
   - Use appropriate search tools
   - Read relevant files in parallel when possible
   - Document findings for user

## Project-Specific Notes

### Current State

- Repository is newly initialized
- No codebase currently exists
- Branch: `claude/claude-md-mi99vrg8ily7flo9-017RPJG6YDikZS3GK1xKUvRC`
- Clean working directory

### Future Considerations

As this repository grows, update this section with:
- Technology stack (languages, frameworks, libraries)
- Build and test commands
- Development environment setup
- API documentation
- Architecture decisions
- Known issues or technical debt
- Deployment processes

## Quick Reference

### Common Commands

```bash
# Git Operations
git status                              # Check working directory status
git add <file>                          # Stage file
git commit -m "type: message"           # Commit changes
git push -u origin <branch>             # Push to remote

# Exploration
ls -la                                  # List files
find . -name "pattern"                  # Find files
git log --oneline -10                   # View recent commits
git diff                                # View changes

# Branch Management
git branch                              # List branches
git checkout -b <branch-name>           # Create and switch to branch
git branch -d <branch-name>             # Delete branch
```

### AI Assistant Checklist

Before completing any task:

- [ ] Used TodoWrite for task planning (if multi-step)
- [ ] Read relevant files to understand context
- [ ] Made changes using appropriate tools
- [ ] Tested changes (if applicable)
- [ ] Updated documentation (if needed)
- [ ] Committed with clear message
- [ ] Pushed to correct branch
- [ ] Marked all todos as completed
- [ ] Provided summary to user

## Resources

- **Git Documentation**: https://git-scm.com/doc
- **GitHub CLI**: https://cli.github.com/manual/
- **Claude Code Docs**: https://docs.claude.com/en/docs/claude-code/

## Maintenance

This file should be updated whenever:
- Project structure changes significantly
- New development workflows are established
- Conventions or standards are modified
- New tools or technologies are adopted
- Issues or patterns emerge that need documentation

---

**Last Updated**: 2025-11-21
**Version**: 1.0.0
**Maintained By**: AI Assistant (Claude Code)
