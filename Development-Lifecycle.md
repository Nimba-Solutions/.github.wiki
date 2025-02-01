## Prerequisites
- Access to GitHub repository
- [Salesforce CLI & CumulusCI installed and configured](https://cumulusci.readthedocs.io/en/latest/get-started.html)

## Process

### 1. Starting Work
1. Update your Issue Status to "In Progress"
2. Create a feature branch:

```bash
# Ensure you have the latest content from github
git checkout main
git pull

# Create a new branch
git checkout -b feature/123-description
```

### 2. Setting Up Development Environment

1. Create a new scratch org and deploy the project:

```bash
cci flow run dev_org --org dev
```
> [!IMPORTANT]  
> If a Dev Org _already exists_ before running the dev_org flow, it will _not_ create a new one. This can be incredibly convenient, but be aware this may produce unexpected conflicts if the same Dev Org is used across multiple feature branches

### 2. Development
1. Log into your scratch org:

```bash
cci org browser dev
```

2. Make your changes in the Salesforce UI or IDE
3. Test your changes thoroughly

### 4. Source Control
1. Retrieve changes from org:

```bash
cci task run retrieve_changes --org dev
```

2. Review changes in VS Code

3. Commit the stuff you want to keep, and push to github:

```bash
git commit -m "Add new validation rules"
git push -u origin feature/ADO-123-description
```

### 5. Pull Request & CI
1. Create Pull Request in GitHub
2. Monitor feature-test pipeline in GitHub Actions
3. Address any test failures or code review feedback

### 6. QA Process
1. Once pipeline passes, update issue status to "QA Ready"
2. QA will test in dedicated QA org
3. If issues found:
   - Status returns to "In Progress"
   - Make necessary fixes
   - Repeat steps 3-5

### 7. Final Approval
1. Obtain required PR approvals
2. Ensure all tests pass
3. QA approval4. Update ADO status to "Ready for Merge"

### 8. Merge
1. Squash and merge PR in GitHub
2. Delete feature branch
3. Update ADO status to "Done"
4. Clean up local environment:

```bash
git checkout main
git pull
git branch -d feature/ADO-123-description
cci org scratch delete dev
```

## Tips
- Always sync with main before creating feature branch
- One feature branch per work item
- Keep commits atomic and well-described
- Monitor CI/CD pipelines closely
- Regular communication in ADO work item comments