## General Principles
- Regularly refer to the [Salesforce Metadata Coverage Report](https://developer.salesforce.com/docs/metadata-coverage) and:
  - Avoid leveraging metadata types which are unsupported by `Unlocked Packaging`
  - Avoid modifying Standard or Managed Metadata Types

### Commit Messages

Well-crafted commit messages are essential for maintaining a clear project history and enabling effective collaboration. They serve as a permanent record of what changes were made and why, making them crucial for debugging, code reviews, and project maintenance. In more sophisticated implementations, commit messages can also be used to automate the generation of high quality release notes, trigger specific CI/CD workflows based on commit patterns, and more!

> [!TIP]
> Commit your work frequently! Small, focused commits are much easier to review, debug, and if necessary, revert. While large commits might feel more efficient, they often combine multiple logical changes, making it harder to track down issues or understand the evolution of the codebase. Don't worry about having too many commits - they can always be consolidated ("squashed") later if needed.

#### Formatting
- Begin with a capital letter
- Don't end with a period
- Be specific but concise
- Use the "imperative mood" ("Add", "Fix", "Change") rather than past tense ("Added", "Fixed", "Changed")... 
  - One helpful strategy is to try to more or less finish the statement `This commit will  <your message>`, e.g.:
    - `Improve validation in the Account Service flow`
    - `Introduce some personalization options to our Vendor Partner Portal`
    - `Increase test coverage`
    - `Add CustomJunctionObject__c for more robust reporting`
- A commit message should typically be fewer than 70 chars
  - Longer commit messages are permissible if they use multiple lines, e.g.: 
    ```md
       Improve validation in the Account Service flow by:
        - Making the validation date-aware
        - Fixing some regex expressions for email address recognition
    ```
  - Include relevant ticket/issue numbers at the end (e.g., Add new validation rules [PROJ-123])
  - For breaking changes, prefix with BREAKING: or ! (e.g., BREAKING: Change authentication flow)
  - Use conventional commit prefixes for clarity:
    - feat: for new features
    - fix: for bug fixes
    - docs: for documentation changes
    - style: for formatting changes
    - refactor: for code restructuring
    - test: for adding/modifying tests
    - chore: for maintenance tasks

***

### Naming Conventions
- Avoid arbitrary prefixes (If necessary, adopt Package Namespaces)
- Use clear, descriptive names that convey _purpose_
- Avoid abbreviations
- Labels & API Names should generally match
- Keep names under 40 characters when possible
- Avoid special characters in Labels
- Use camelCase for variables and methods
  - :white_check_mark: `primaryContact`
  - :white_check_mark: `isActive`
  - :x: `primary_contact`
  - :x: `IsActive`
- Use PascalCase for custom objects and fields
  - :white_check_mark: `CustomObject__c`
  - :white_check_mark: `CustomField__c`


## Objects & Fields
- Use PascalCase for custom objects and fields
  - Avoid using underscores
- Use singular nouns for object names
- Avoid modifying the following Standard Metadata Types:
  - Standard Page Layouts
  - Standard Flexipages
  - Standard Search Layouts
  - Standard Compact Layouts
  - Standard Value Sets (e.g. `Opportunity Stage` Picklist)
- When creating fields, always add them to the relevant Permission Set(s)
- Avoid changing field Data Types (generally better to _introduce a new field_ and _deprecate the old one_ as opposed to changing its type)
- Junction object names should reflect their primary relationships (eg a junction object joining `Survey__c` and `Page__c` should be called `SurveyPage__c`)

Use suffix to indicate field types if the type of field is not present in the field label. Where possible, include the data type in the field label.  This helps in easily identifying and understanding the field's purpose at a glance. Below are specific conventions for various field types:

| Field Type | Example Field Label | Example API Name | Notes |
|------------|-------------|----------------|--------|
| Most Fields | Annual Revenue | AnnualRevenue__c | No suffix needed |
| Lookup/Master-Detail | Account Manager | AccountManagerId__c | Use Id suffix |
| Date | Start Date | StartDate__c | Use Date when needed to distinguish from DateTime |
| DateTime | Start Time | StartDateTime__c | Use DateTime when needed to distinguish from Date |
| Percent | Discount | DiscountPct__c | Use Pct only when "Percent" isn't clear in name |
| Number | Sequence | SequenceNum__c | Use Num only when disambiguation needed |
| Legacy System IDs | Legacy LCS ID | LegacyLcsId__c | Use Id suffix |
> [!NOTE]  
> Most field types don't need type indicators - the name should describe its purpose clearly. Only use suffixes when they add clarity or help distinguish between similar fields.

# Apex and Flow Naming Conventions

## Class Naming

### General Class Rules
- Use PascalCase for all class names
- Classes should be nouns (e.g., `UserService`)
- Avoid abbreviations unless universally understood (e.g., `Id`, `Http`)

### Specific Class Types
- **Test Classes**: Suffix with `Test`
- **Trigger Handlers**: Suffix with `TriggerHandler`
- **Triggers**: Suffix with `Before` or `After` to indicate execution order
  - Example: `AccountTriggerBefore`
- **Utility Classes**: Suffix with `Util`
- **Scheduled Jobs**: Suffix with `Schedule`
- **Invocable Classes**: Suffix with `Action`
  - Example: `AccountMergeAction`
  - Always include human-friendly Labels and Descriptions
    - Label example: `Merge Accounts`
    - Description example: `This action attempts to automatically merge two account records`
- **Exception Classes**: Suffix with `Exception`
  - Example: `InvalidAccountException`

### Interface Naming
- Avoid "I" prefix for interfaces
  - ✅ Use: `PayableInterface`
  - ❌ Avoid: `IPayable`

### Composable Architecture Pattern
```
Account/
├── AccountApi         # Contains @RestResource methods
├── AccountController  # Controller layer
├── AccountService     # Business logic layer
├── AccountRepository  # CRUD operations
└── Client/...         # Optional client classes in a folder
```

## Method Naming

### General Method Rules
- Use camelCase
- Methods should be verbs
- Example: `getUserById`

### Common Method Prefixes
- **Accessors**: Use `get`/`set`
- **Complex Operations**: Use `compute`/`calculate`
- **General Actions**: Start with verbs
  - Examples: `getData`, `processRecord`, `validateInput`

### Test Methods
- Prefix with `test`
- Use descriptive names explaining the scenario
- ✅ Good Examples:
  - `testUpdateAccountWithValidData`
  - `testThrowsExceptionWhenEmailInvalid`
- ❌ Avoid arbitrary suffixes

## Variable Naming

### General Variable Rules
- Use camelCase
- Use meaningful plural/singular forms

### Collection Naming
✅ Correct Examples:
- `List<Account> accounts`
- `Account primaryAccount`
- `List<Contact> activeContacts`

❌ Incorrect Examples:
- `List<Account> account`
- `Account accounts`
- `List<Contact> contact`

### Boolean Naming
Use these prefixes:
- **is**: For state
  - Examples: `isValid`, `isActive`
- **has**: For possession
  - Examples: `hasPermission`, `hasChildren`
- **should**: For conditions
  - Examples: `shouldProcess`, `shouldUpdate`

### Constants
- Use UPPER_SNAKE_CASE
- Example: `MAX_ATTEMPTS`

## Validation Rules
- Use all-caps snake-case for Validation Rule names (e.g., `REQUIRE_CONTACT_METHOD`)
- Start with a verb describing the restriction:
  - `PREVENT_DUPLICATE_NAME`
  - `PREVENT_NULL_LASTNAME`
  - `REQUIRE_ROLE_ADMIN`
- Error messages should:
  - Use clear, user-friendly language
  - Include specific resolution steps
  - Example: "Please provide at least one contact method (Email or Phone)"

## Reports & Dashboards
- Use underscore (_) instead of spaces in report and dashboard names
- Start with the primary object name (e.g., "Opportunity_Pipeline_Summary")
- Use consistent folder structure:
  - Format: `Department/Team/Category/Report_Name`
  - Example: `Sales/Pipeline/Opportunity/Opportunity_Pipeline_Summary`
- For time-based reports, include date:
  - Format: `Report_Name_YYYY_MM`

## User Interface
- Use verb phrases for button and link names
- For custom labels, use all-caps snake-case `OBJECT_ACTION_PURPOSE` (e.g., `ACCOUNT_CREATE_ERROR`, `ACCOUNT_CREATE_SUCCESS`, `USER_SIGNIN_WELCOME`)

## Lightning Web Components (LWC)
- Use kebab-case for component names (e.g., "my-component")
- Use camelCase for properties and methods
- Suffix service components with "Service" (e.g., "dataService")
- Follow DRY & SOLID principles
- File naming conventions:
  - HTML template: `myComponent.html`
  - JavaScript: `myComponent.js`
  - CSS: `myComponent.css`
  - Test: `myComponent.test.js`
- Private methods/properties should start with underscore
- Event handler methods should end with `Handler` (e.g., `clickHandler`)

## Flows
- Use PascalCase for flow names
- Do not include redundant information in the Flow Name and Label
- A single flow should be roughly analogous to a single Apex Method:
  - Name follows typical verb-noun conventions: (e.g., `CreateNewAccount`, `UpdateOpportunityStage`, `GetOpportunityProducts`)
  - Single-Responsibility
  - Reusable
  - Self-contained
- Avoid using the default screen header in Screen Flows
  - Instead, disable the header and insert a "display text" element with a user-friendly title
  - Tip: For screen flows with many screens, consider creating a Text Template variable to avoid creating the title in every screen
- Variable naming conventions:
  - Input variables: prefix with `in_`
  - Output variables: prefix with `out_`
  - Collection variables: suffix with `_Collection`
  - Loop variables: suffix with `_Current`

## Page Layouts
- Use PascalCase for page layout names
- Avoid modifying Standard Page Layouts
- Include the object name and any specific use case (e.g., `AccountSalesLayout`, `ContactSupportLayout`)

## Flexipages
- Use PascalCase for Flexipage names
- Avoid modifying Standard Flexipages
- Include the purpose or app name (e.g., `AccountDetailPage`, `SalesConsoleHomePage`)

## Custom Settings
- Avoid using these altogether. They are not CICD-friendly.
- Instead, rely on Custom Metadata Types and/or Custom Permissions where applicable

## Custom Metadata Types
- Use PascalCase for custom metadata type names
- Suffix with `Setting` or `Config` (e.g., `EmailServiceSetting`, `IntegrationConfig`)

## Custom Permissions
- Use PascalCase for custom permission names
- Create one `Custom Permission` per Persona-based custom permissions (e.g. `isCallCenterUser`, `isFieldServiceManager`)
  - Add these^ custom permissions to a permissionSet & permissionSetGroup of the same name (e.g. `CallCenterUser`, `FieldServiceManager`)
  - In addition to sanitizing your permission schema, this also gives you some pretty incredible super powers...
#### Checking perms in Apex
```apex
public void updateServiceCase(Case record) {
    // Check if user has field service permissions
    if (!FeatureManagement.checkPermission('isFieldServiceManager')) {
        throw new CustomException('You do not have permission to update service cases');
    }
    
    // Proceed with update
    update record;
}
```

#### Checking perms in Formulas/Validation Rules
```
AND(
    ISCHANGED(Status),
    NOT($Permission.isCallCenterUser)
)
```
