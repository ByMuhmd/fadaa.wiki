This document outlines the process for creating, reviewing, and merging pull requests in the FADA' project.

## Table of Contents

1. [Creating a Pull Request](#creating-a-pull-request)
2. [Pull Request Template](#pull-request-template)
3. [Code Review Process](#code-review-process)
4. [Addressing Feedback](#addressing-feedback)
5. [Merging Process](#merging-process)
6. [Best Practices](#best-practices)

## Creating a Pull Request

1. **Create a Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Your Changes**
   - Follow the [Coding Standards](Coding-Standards.md)
   - Write tests for new features
   - Update documentation

3. **Commit Your Changes**
   ```bash
   git add .
   git commit -m "feat(scope): short description"
   ```

4. **Push Your Branch**
   ```bash
   git push origin feature/your-feature-name
   ```

5. **Open a Pull Request**
   - Go to the repository on GitHub
   - Click "New Pull Request"
   - Select the base branch (usually `develop`)
   - Fill in the PR template
   - Request reviewers
   - Add relevant labels

## Pull Request Template

```markdown
## Description

[Provide a brief description of the changes in this PR]

## Related Issues

- Fixes #issue-number
- Related to #issue-number

## Type of Change

- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Refactoring
- [ ] Test updates

## Checklist

- [ ] I have performed a self-review of my own code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally with my changes
- [ ] Any dependent changes have been merged and published in downstream modules
- [ ] I have checked my code and corrected any misspellings

## Screenshots/Videos

[If applicable, add screenshots or screen recordings to help explain your changes]
```

## Code Review Process

1. **Initial Review**
   - Automated checks (CI) run
   - Code owners are automatically requested for review
   - Reviewers examine the code for:
     - Code quality
     - Adherence to standards
     - Test coverage
     - Potential bugs
     - Security implications

2. **Review Feedback**
   - Reviewers leave comments directly on the PR
   - Comments should be:
     - Constructive and specific
     - Actionable
     - Respectful

3. **Required Approvals**
   - At least one approval required from code owners
   - All CI checks must pass
   - No unresolved discussions

## Addressing Feedback

1. **Make Changes**
   - Push new commits to address feedback
   - Use `git commit --fixup` or `git commit --squash` when appropriate

2. **Respond to Comments**
   - Mark resolved comments as resolved
   - Provide explanations for any feedback not addressed

3. **Request Re-review**
   - Use "Re-request review" in GitHub
   - Or mention reviewers with `@username`

## Merging Process

1. **Squash and Merge**
   - Use "Squash and merge" for feature branches
   - Write a clear, descriptive commit message
   - Follow the conventional commit format

2. **Delete Branch**
   - Delete the feature branch after merging
   - Clean up any remote branches

3. **Update Local Repository**
   ```bash
   git checkout develop
   git pull origin develop
   git branch -d feature/your-feature-name
   git fetch --prune
   ```

## Best Practices

### For PR Authors
- Keep PRs small and focused
- Write clear, descriptive PR titles
- Reference related issues
- Update documentation
- Add tests for new features
- Run tests locally before pushing
- Address all feedback before merging

### For Reviewers
- Review within 24-48 hours
- Be kind and constructive
- Focus on code, not the author
- Explain your reasoning
- Suggest improvements
- Acknowledge good work

### Commit Messages
- Use the conventional commit format
- Keep the subject line under 50 characters
- Use the imperative mood ("Add" not "Added" or "Adds")
- Include the issue number if applicable

Example:
```
feat(auth): add password reset functionality

- Add password reset endpoint
- Create reset password UI
- Send password reset email

Fixes #123
```

## Handling Large PRs

For large changes, consider:
1. Breaking into smaller, logical PRs
2. Creating a feature branch with multiple PRs
3. Using draft PRs for early feedback
4. Scheduling a pairing session for complex changes

## Reverting Changes

If a PR causes issues:
1. Create a revert PR:
   ```bash
   git checkout develop
   git pull
   git checkout -b revert-pr-123
   git revert <merge-commit-hash>
   git push origin revert-pr-123
   ```
2. Open a PR with the revert
3. Follow the normal review process

## Common Issues

### Merge Conflicts
1. Update your branch:
   ```bash
   git checkout develop
   git pull
   git checkout your-branch
   git rebase develop
   ```
2. Resolve conflicts
3. Continue rebase:
   ```bash
   git add .
   git rebase --continue
   git push --force-with-lease
   ```

### Failing Tests
1. Run tests locally
2. Check CI logs
3. Fix the issue
4. Push the fix

### Stale Branches
Branches older than 30 days may be automatically deleted. To keep a branch active:
1. Comment on the PR
2. Push a new commit
3. Request an extension from maintainers
