# Development Lifecycle Guide

## Prerequisites

- GitHub repository access
- Development tools installed:
  - [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli)
  - [CumulusCI](https://cumulusci.readthedocs.io/en/latest/get-started.html)

## Overview

### Development Phases
1. Requirements & Planning
   - Draft requirements
   - Complete UAT scripts
   - Assign developer

2. Development
   - Create development org
   - Implement changes
   - Retrieve and commit changes

3. Testing
   - Create test org
   - Execute test cases
   - Document results

4. Review & Merge
   - Submit for review
   - Address feedback
   - Merge to main branch


## Detailed Process

### 1. Project Setup

#### Update Status
- Change issue status to "In Progress"

#### Create Feature Branch
```bash
# Get latest main branch
git checkout main
git pull

# Create feature branch
git checkout -b feature/123-description
```

### 2. Development Environment

#### Create Scratch Org
```bash
cci flow run dev_org --org dev
```

> [!IMPORTANT]  
> Running `dev_org` flow with an existing Dev Org will not create a new one. This can be convenient but may cause conflicts if used across multiple feature branches.

#### Access Org
```bash
cci org browser dev
```

### 3. Development Process

1. **Make Changes**
   - Use Salesforce UI or IDE
   - Follow coding standards
   - Write/update tests

2. **Local Testing**
   - Run all tests
   - Verify functionality
   - Check for side effects

3. **Retrieve Changes**
   ```bash
   cci task run retrieve_changes --org dev
   ```

4. **Version Control**
   ```bash
   # Review changes in VS Code first
   git commit -m "Add new validation rules"
   git push -u origin feature/ADO-123-description
   ```

### 4. Code Review Process

1. **Submit Pull Request**
   - Create PR in GitHub
   - Link related issues
   - Add description of changes

2. **CI/CD Pipeline**
   - Monitor GitHub Actions
   - Fix any test failures
   - Address code review feedback

### 5. Quality Assurance

1. **QA Handoff**
   - Update status to "QA Ready"
   - Provide testing notes
   - Link to test cases

2. **QA Process**
   - QA tests in dedicated org
   - Document any issues
   - If issues found:
     1. Return to "In Progress"
     2. Fix issues
     3. Repeat review process

### 6. Final Steps

#### Approval Process
1. Obtain required PR approvals
2. Verify all tests pass
3. Get QA sign-off
4. Update status to "Ready for Merge"

#### Merge & Cleanup
1. **GitHub**
   ```bash
   # Squash and merge PR
   # Delete feature branch
   ```

2. **Local Cleanup**
   ```bash
   git checkout main
   git pull
   git branch -d feature/ADO-123-description
   cci org scratch delete dev
   ```

3. **Update Status**
   - Mark issue as "Done"
   - Add completion notes

## Best Practices

### Version Control
- Sync with main before branching
- One feature per branch
- Write clear commit messages
- Keep commits focused

### Communication
- Update issue comments regularly
- Flag blockers early
- Document important decisions

### Quality
- Test thoroughly
- Follow coding standards
- Monitor CI/CD pipelines
- Write clear documentation