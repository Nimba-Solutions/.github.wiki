# Development Lifecycle Guide

## Flow

```mermaid
graph LR
    A[Backlog] --> B[Ready for Dev] --> C[In Progress] --> D[Ready for QA] --> E[Ready for UAT] --> F[Done]
```

## Prerequisites

- GitHub repository access
- [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli) and [CumulusCI](https://cumulusci.readthedocs.io/en/latest/get-started.html) installed

---

## 1. Draft & Refine Requirements

**Status:** Backlog → Drafting → Refinement → Ready for Dev

Work with stakeholders to document:
- Business need and functional requirements
- Technical specifications (triggers, queries, limits)
- Out of scope items
- User acceptance test scripts with prerequisites, steps, and expected results

Requirements and UAT scripts must be approved by product owner and QA before development begins.

---

## 2. Set Up Environment

**Status:** Ready for Dev

```bash
# Create feature branch
git checkout main && git pull
git checkout -b feature/123-description

# Create dev org
cci flow run dev_org --org feature-123
cci task run load_dataset -o mapping datasets/mapping.yml
cci org browser feature-123
```

> **Important:** One org per feature branch. Delete old orgs before creating new ones.

---

## 3. Develop & Commit

**Status:** In Progress

1. Update ticket status to "In Progress"
2. Implement changes following coding standards
3. Write unit tests (target >90% coverage)
4. Test locally

```bash
# Retrieve and commit changes
cci task run retrieve_changes --org feature-123
git add .
git commit -m "Add feature description"
git push -u origin feature/123-description
```

---

## 4. Pull Request & Review

**Status:** Ready for Review → In Review

Create PR with:
- Summary of changes
- Dependencies (other PRs that must merge first)
- Testing notes
- Links to related issues and UAT scripts

Respond to review feedback with commit references. Update status after each review round.

---

## 5. QA Testing

**Status:** Ready for QA → In QA

```bash
# Create QA org
cci flow run qa_org --org qa-123
cci task run load_custom_data --org qa-123
```

Execute UAT scripts and document results:
- Test case, date, tester, pass/fail
- Performance metrics for bulk operations
- Any bugs found (create separate tickets)

---

## 6. Merge & Deploy

**Status:** Ready to Deploy → Done

### Pre-merge checklist
- [ ] All tests passing, coverage >90%
- [ ] Technical review approved
- [ ] QA sign-off received
- [ ] Product owner approval
- [ ] Documentation updated

### Deploy and clean up
```bash
# Validate deployment
cci flow run deploy_feature --org qa-123 --validate-only

# After merge
git checkout main && git pull
git branch -d feature/123-description
cci org scratch delete feature-123
cci org scratch delete qa-123
```

Close issues and notify stakeholders.

---

## Quick Reference

| Task | Command |
|------|---------|
| List orgs | `cci org list` |
| Delete org | `cci org scratch delete <name>` |
| Open org | `cci org browser <name>` |
| Retrieve changes | `cci task run retrieve_changes --org <name>` |
| Run tests | `cci task run run_tests --org <name>` |
| Check limits | `sfdx force:limits:api:display` |
