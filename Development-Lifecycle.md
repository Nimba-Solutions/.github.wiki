# Development Lifecycle Guide

## Status Flow Overview
```mermaid
graph LR
    A[Backlog] --> B[Drafting]
    B --> C[Refinement]
    C --> D[Ready for Dev]
    D --> E[In Progress]
    E --> F[Ready for Review]
    F --> G[In Review]
    G --> H[Ready for QA]
    H --> I[In QA]
    I --> J[Ready to Deploy]
    J --> K[Done]
    I -.-> E[Back to In Progress]
    G -.-> E[Back to In Progress]
```

## Prerequisites
- GitHub repository access
- Development tools installed:
  - [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli)
  - [CumulusCI](https://cumulusci.readthedocs.io/en/latest/get-started.html)

## Development Process

### 1. Draft the Requirement
**Status**: Backlog → Drafting → Refinement

Work with stakeholders to create a clear, detailed requirement document. Requirements must be approved by product owner before proceeding.

Example requirement:
```markdown
## Account Validation Enhancement
**Business Need**: Prevent duplicate accounts based on name and billing postal code.

### Functional Requirements
1. Before an Account is created/updated, check for existing accounts with:
   - Same Account Name (case-insensitive)
   - Same BillingPostalCode
   
2. If match found:
   - Block save operation
   - Display error: "Possible duplicate account found: [Account Name]"
   - Provide link to potential duplicate

3. Admin Override:
   - Users with permission can bypass duplicate check
   - System logs override actions

### Technical Specifications
- Create new Apex trigger on Account (before insert, before update)
- Build SOQL query optimized for large orgs
- Add custom setting for admin override
- Maximum query: 50,000 rows
- Response time: < 1 second

### Out of Scope
- Fuzzy name matching
- Historical duplicate cleanup
- Batch duplicate detection
```

### 2. Complete the User Acceptance Test Scripts
**Status**: Refinement → Ready for Dev

Write detailed test scripts that will serve as the acceptance criteria for the feature. These must be reviewed and approved by QA team and product owner.

Example test scripts:
```markdown
## Account Validation Test Scripts

### Test Case 1: Prevent Duplicate Account Creation
**Prerequisites**:
- Existing account: "Acme Corp" with postal code "12345"
- Regular user without override permission

**Steps**:
1. Navigate to Account tab
2. Click "New"
3. Enter:
   - Account Name: "ACME CORP"
   - Billing Postal Code: "12345"
4. Click "Save"

**Expected**:
- Save operation blocked
- Error shows: "Possible duplicate account found: Acme Corp"
- Error includes link to existing account
- Clicking link navigates to existing account

### Test Case 2: Admin Override
**Prerequisites**:
- Existing account: "Acme Corp" with postal code "12345"
- User has admin override permission

**Steps**:
1. Navigate to Account tab
2. Click "New"
3. Enter:
   - Account Name: "ACME CORP"
   - Billing Postal Code: "12345"
4. Click "Save"

**Expected**:
- Save operation succeeds
- New account created
- System log shows override action with user details

### Test Case 3: Case Sensitivity Check
**Prerequisites**:
- Existing account: "ACME CORP" with postal code "12345"

**Steps**:
1. Navigate to Account tab
2. Click "New"
3. Enter:
   - Account Name: "acme corp"
   - Billing Postal Code: "12345"
4. Click "Save"

**Expected**:
- Save operation blocked
- Error shows: "Possible duplicate account found: ACME CORP"
- Error includes link to existing account
```

### 3. Set Up Development Environment
**Status**: Ready for Dev

#### Environment Management
1. Clean up existing environments:
```bash
# List existing orgs
cci org list

# Delete old feature orgs if they exist
cci org scratch delete feature_123_old

# Check scratch org limits
sfdx force:limits:api:display
```

2. Create feature branch:
```bash
# Get latest main branch
git checkout main
git pull

# Create feature branch
git checkout -b feature/123-account-validation

# If dependent on another PR
git checkout feature/122-prerequisite-feature
git checkout -b feature/123-account-validation
```

3. Create development org:
```bash
# Create and setup dev org
cci flow run dev_org --org dev

# Import test data
cci task run load_dataset -o mapping datasets/mapping.yml

# Open org
cci org browser dev
```

> [!IMPORTANT]  
> - One org per feature branch
> - Delete old orgs before creating new ones
> - Document any org configuration steps

### 4. Implement Changes
**Status**: Ready for Dev → In Progress

First, update the issue status to "In Progress" as you begin development work.

Make your changes in the development org, following established patterns and best practices.

Example implementation:
```apex
public with sharing class AccountDuplicateValidator {
    @TestVisible
    private static final String ERROR_MESSAGE = 'Possible duplicate account found: {0}';
    
    public static void validateDuplicates(List<Account> accounts) {
        Set<String> postalCodes = new Set<String>();
        Set<String> names = new Set<String>();
        
        for(Account acc : accounts) {
            if(acc.BillingPostalCode != null) {
                postalCodes.add(acc.BillingPostalCode);
                names.add(acc.Name.toLowerCase());
            }
        }
        
        Map<Id, Account> existingAccounts = new Map<Id, Account>(
            [SELECT Id, Name, BillingPostalCode 
             FROM Account 
             WHERE BillingPostalCode IN :postalCodes 
             AND Name IN :names]
        );
        
        // Validation logic...
    }
}
```

Development checklist:
- Follow coding standards
- Write unit tests
- Document changes
- Test functionality locally
- Check for side effects

### 5. Source Control
**Status**: In Progress

#### Handling Dependencies
If your feature depends on unreleased changes:
```bash
# First, ensure dependent feature is up to date
git checkout feature/122-prerequisite-feature
git pull origin feature/122-prerequisite-feature

# Rebase your feature branch
git checkout feature/123-account-validation
git rebase feature/122-prerequisite-feature

# Force push if already pushed
git push --force-with-lease
```

Retrieve and commit your changes:
```bash
# Retrieve changes
cci task run retrieve_changes --org dev

# Review changes
git status

# Expected output:
#   force-app/main/default/classes/AccountDuplicateValidator.cls
#   force-app/main/default/classes/AccountDuplicateValidator.cls-meta.xml
#   force-app/main/default/triggers/AccountDuplicateCheck.trigger

# Commit and push
git add .
git commit -m "Add account duplicate validation"
git push -u origin feature/123-account-validation
```

### 6. Submit Pull Request
**Status**: In Progress → Ready for Review → In Review

Create a detailed pull request and handle the review process:

1. Initial submission:
```markdown
## Account Validation Enhancement

This PR implements duplicate account prevention based on name and postal code.

### Dependencies
- Requires #122 to be merged first
- Update this PR's base branch to main after #122 is merged

### Changes
- New AccountDuplicateValidator class
- New AccountDuplicateCheck trigger
- Custom setting for admin override
- Unit tests with 95% coverage

### Testing Notes
1. Created accounts with matching names
2. Tested case sensitivity
3. Verified large org performance
4. Tested admin override functionality

### Related Items
Fixes: #123
UAT Script: #124
```

2. Handling Review Feedback:
```markdown
## Review Response - Round 1

### Feedback Addressed
1. Fixed SOQL optimization (commit a1b2c3d)
2. Added error logging (commit e4f5g6h)
3. Updated test coverage (commit i7j8k9l)

### Outstanding Questions
1. @reviewer Should we add batch processing?
2. @architect Confirm query optimization approach
```

### 7. Testing Process
**Status**: In Review → Ready for QA → In QA

#### Test Environment Setup
1. Create isolated QA org:
```bash
# Create QA org
cci flow run qa_org --org qa

# Load test data
cci task run load_custom_data --org qa
```

2. Verify test data:
```bash
# Run data verification
cci task run verify_test_data --org qa
```

#### Execute Test Cases
1. Follow UAT scripts systematically:
```markdown
## Test Execution Log

### Test Case 1: Prevent Duplicate Account Creation
**Date**: 2024-01-20
**Tester**: Mike Johnson
**Result**: PASS
**Notes**: 
- Verified with 100, 1000, 10000 record volumes
- Checked error message formatting
- Validated link functionality

### Test Case 2: Admin Override
**Date**: 2024-01-20
**Result**: FAIL
**Notes**:
- Permission set assignment not working
- Created BUG-457 for tracking
```

#### Performance Testing
```markdown
### Load Testing Results
| Operation          | 10k Records | 50k Records | 100k Records |
|-------------------|-------------|-------------|--------------|
| Duplicate Check   | 0.3s        | 0.8s        | 1.2s         |
| Admin Override    | 0.2s        | 0.5s        | 0.9s         |

### Bulk Testing
- Tested with 200 records in single transaction
- Verified governor limits
- Checked heap size usage
```

#### Common Issues & Resolutions
1. **Failed Deployments**
```bash
# Check deployment status
cci task run list_dependencies --org qa

# Retry deployment
cci flow run deploy_feature --org qa
```

2. **Data Issues**
```bash
# Reset test data
cci task run delete_test_data --org qa
cci task run load_test_data --org qa
```

### 8. Final Review & Merge
**Status**: In QA → Ready to Deploy → Done

Pre-merge checklist:
```markdown
## Pre-merge Checklist

### Code Quality
✅ All tests passing
✅ Code coverage > 90%
✅ No Apex PMD issues

### Reviews
✅ Technical review (John Smith)
✅ QA sign-off (Mike Johnson)
✅ Product owner approval (Lisa Chen)

### Documentation
✅ Release notes
✅ Technical documentation
✅ User guide updates

### Deployment
✅ Backwards compatible
✅ No permission changes
✅ No data migration needed
```

After merge, clean up:
```bash
git checkout main
git pull
git branch -d feature/123-account-validation
cci org scratch delete dev
```

#### Deployment Verification
```bash
# Validate deployment
cci flow run deploy_feature --org qa --validate-only

# Check test coverage
cci task run run_tests --org qa

# Verify customization impacts
cci task run list_changes --org qa
```

#### Post-Deployment Cleanup
1. Clean up environments:
```bash
# Delete feature org
cci org scratch delete dev

# Delete QA org
cci org scratch delete qa

# Clean up local branches
git checkout main
git pull
git branch -d feature/123-account-validation
git remote prune origin
```

2. Update related items:
   - Close associated issues
   - Update documentation
   - Notify stakeholders

## Best Practices

### Environment Management
- One org per feature branch
- Clean up orgs after use
- Document org configuration
- Maintain test data consistency

### Dependency Management
- Document PR dependencies
- Update dependent PRs
- Coordinate merges
- Handle conflicts early

### Testing Strategy
- Follow UAT scripts exactly
- Document test data requirements
- Include performance testing
- Test error scenarios

### Review Process
- Respond to all comments
- Document feedback resolution
- Update tests for edge cases
- Maintain PR description