# Development Lifecycle Guide

## Prerequisites
- GitHub repository access
- Development tools installed:
  - [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli)
  - [CumulusCI](https://cumulusci.readthedocs.io/en/latest/get-started.html)

## Development Process

### 1. Draft the Requirement
Start by creating a clear, detailed requirement document. Update the issue status to "In Progress".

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

### Technical Specifications
- Create new Apex trigger on Account (before insert, before update)
- Build SOQL query optimized for large orgs
- Add custom setting for admin override
- Maximum query: 50,000 rows
- Response time: < 1 second
```

### 2. Complete the User Acceptance Test Scripts
Write comprehensive test scripts before development begins. These serve as both validation criteria and clear requirements.

Example test script:
```markdown
## Test Scenario 1: Create Duplicate Account
1. Prerequisites:
   - Existing account: "Acme Corp" with postal code "12345"
   
2. Steps:
   a. Navigate to Account tab
   b. Click "New"
   c. Enter:
      - Account Name: "ACME CORP"
      - Billing Postal Code: "12345"
   d. Click "Save"
   
3. Expected Result:
   - Save blocked
   - Error message: "Possible duplicate account found: Acme Corp"
   - Link to existing account displayed
```

### 3. Set Up Development Environment

First, create your feature branch:
```bash
# Get latest main branch
git checkout main
git pull

# Create feature branch
git checkout -b feature/123-account-validation
```

Then create your development org:
```bash
# Create and setup dev org
cci flow run dev_org --org dev

# Import test data
cci task run load_dataset -o mapping datasets/mapping.yml

# Open org
cci org browser dev
```

> [!IMPORTANT]  
> Running `dev_org` flow with an existing Dev Org will not create a new one. This can be convenient but may cause conflicts if used across multiple feature branches.

### 4. Implement Changes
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

Create a detailed pull request:
```markdown
## Account Validation Enhancement

This PR implements duplicate account prevention based on name and postal code.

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

### 7. Testing Process

Create and set up QA org:
```bash
# Create QA org
cci flow run qa_org --org qa

# Load test data
cci task run load_custom_data --org qa

# Deploy feature branch
cci flow run deploy_feature --org qa
```

Example test results:
```markdown
## Test Results: Account Validation

### Functional Testing
✅ Basic duplicate detection
✅ Case insensitive matching
✅ Postal code validation
✅ Admin override functionality

### Performance Testing
- 10k accounts: 0.3s response
- 50k accounts: 0.8s response
- 100k accounts: 1.2s response

### Issues Found
1. Error message missing link (BUG-456)
2. Performance degradation above 200k records
```

### 8. Final Review & Merge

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