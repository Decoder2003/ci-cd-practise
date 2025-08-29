# DevOps (CI-CD)

![alt text](image.png)

Here's the complete GitHub setup for your three-environment workflow:

## Branch Protection Setup

**Main/Master Branch Protection:**
Go to Settings → Branches → Add rule for `main`:

- Require pull request reviews before merging
- Require status checks to pass (CI tests)
- Require branches to be up to date before merging
- Restrict pushes to main (only through PRs)
- Require review from code owners

**Develop Branch Protection:**
Similar rules but slightly more relaxed:

- Require pull request reviews
- Require status checks
- Allow direct pushes from maintainers (optional)

## Branch Strategy Configuration

**Create and Configure Branches:**

```bash
# Create main branches
git checkout -b develop
git push -u origin develop

# Set develop as default branch for new PRs
# (GitHub Settings → General → Default branch)
```

**Branch Naming Conventions:**

- `main` - Production-ready code
- `preview` - Integration branch
- `develop` - Development branch

## GitHub Actions Workflow Files

Create `.github/workflows/` directory with these workflow files:

**Development Deployment (.github/workflows/deploy-dev.yml):**

```yaml
name: Deploy to Development
on:
  push:
    branches: [develop]
  pull_request:
    branches: [develop]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: "18"
      - run: npm install
      - run: npm test

  deploy-dev:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/develop'
    steps:
      - name: Deploy to Development Server
        run: |
          # Your development deployment commands
          echo "Deploying to development environment"
```

**Staging Deployment (.github/workflows/deploy-staging.yml):**

```yaml
name: Deploy to Staging
on:
  push:
    branches: ["release/**"]

jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Staging
        run: |
          # Your staging deployment commands
          echo "Deploying to staging environment"
```

**Production Deployment (.github/workflows/deploy-prod.yml):**

```yaml
name: Deploy to Production
on:
  push:
    branches: [main]
  workflow_dispatch: # Allow manual triggering

jobs:
  deploy-production:
    runs-on: ubuntu-latest
    environment: production # Requires manual approval
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Production
        run: |
          # Your production deployment commands
          echo "Deploying to production environment"
```

## Environment Secrets Configuration

**Repository Settings → Secrets and Variables:**

**Development Environment:**

- `DEV_DATABASE_URL`
- `DEV_API_KEY`
- `DEV_SERVER_HOST`

**Staging Environment:**

- `STAGING_DATABASE_URL`
- `STAGING_API_KEY`
- `STAGING_SERVER_HOST`

**Production Environment:**

- `PROD_DATABASE_URL`
- `PROD_API_KEY`
- `PROD_SERVER_HOST`

## GitHub Environments Setup

**Repository Settings → Environments:**

Create three environments:

1. **development** - No special restrictions
2. **staging** - Optional: Require review from team leads
3. **production** - Require review from designated approvers, add deployment delay if needed

## Pull Request Templates

Create `.github/pull_request_template.md`:

```markdown
## Description

Brief description of changes

## Type of Change

- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing

- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed

## Deployment

- [ ] Ready for development environment
- [ ] Ready for staging environment
- [ ] Ready for production environment

## Checklist

- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated if needed
```

## Issue Templates

Create `.github/ISSUE_TEMPLATE/`:

**Bug Report (bug_report.md):**

```markdown
---
name: Bug report
about: Create a report for a bug
title: "[BUG] "
labels: bug
---

## Bug Description

Clear description of the bug

## Environment

- [ ] Development
- [ ] Staging
- [ ] Production

## Steps to Reproduce

1. Step one
2. Step two

## Expected vs Actual Behavior

What should happen vs what actually happens
```

## Workflow Permissions

**Repository Settings → Actions → General:**

- Set workflow permissions to "Read and write permissions"
- Allow GitHub Actions to create and approve pull requests (if needed for automated PRs)

## Status Check Requirements

**Branch Protection → Status Checks:**
Add required status checks:

- `test` (from your CI workflow)
- `build` (if you have separate build jobs)
- Any security scans or code quality checks

## Practical Git Commands for Team

**Starting New Feature:**

```bash
git checkout develop
git pull origin develop
git checkout -b feature/new-feature-name
# Work on feature
git push -u origin feature/new-feature-name
# Create PR to develop branch
```

**Creating Release:**

```bash
git checkout develop
git pull origin develop
git checkout -b release/v1.2.0
git push -u origin release/v1.2.0
# Test in staging, fix bugs
# When ready, create PR to main
```

**Hotfix Process:**

```bash
git checkout main
git pull origin main
git checkout -b hotfix/critical-fix
# Fix issue
git push -u origin hotfix/critical-fix
# Create PRs to both main and develop
```

## Repository Settings Summary

1. **Default branch:** Set to `develop`
2. **Branch protection:** Enable for `main` and `develop`
3. **Environments:** Create dev, staging, production with appropriate restrictions
4. **Secrets:** Add environment-specific secrets
5. **Actions:** Enable and configure workflow permissions
6. **Teams:** Set up code review teams if you have multiple developers
