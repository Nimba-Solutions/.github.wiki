## General Principles
- Never apply arbitrary prefixes (If necessary, adopt Package Namespaces)
- Use clear, descriptive names that convey purpose *not* type:
  - :white_check_mark: `getAccounts`
  - :x: `varContact`
  - :x: `numAmount`
- Avoid abbreviations
- Labels & API Names should generally match
- Keep names under 40 characters when possible
- Avoid special characters in Labels

## Objects & Fields
- Use PascalCase for custom objects and fields
  - Avoid using underscores
- Use singular nouns for object names
- Avoid modifying standard picklists
- Avoid changing field Data Types (generally better to _introduce a new field_ and _deprecate the old one_ as opposed to changing its type)
- Avoid "Is" or "Has" prefix for checkbox field Labels (API Names - OK)
- For date fields, use suffix "Date" (e.g., "CreationDate")
- For datetime fields, use suffix "DateTime" (e.g., "LastModifiedDateTime")
- Junction object names should reflect their primary relationships (eg a junction object joining `Survey__c` and `Page__c` should be called `SurveyPage__c`)

## Apex
- Use PascalCase for Apex classes
- Apex classes should be nouns (eg `UserService`)
- Use camelCase for variables and methods in Apex
- Apex methods should be verbs (eg `getUserById`)
- Suffix test classes with `Test`
- Suffix trigger handlers with `TriggerHandler`
- Suffix `Before` or `After` in trigger names to indicate execution order (eg `AccountTriggerBefore`)
- Suffix `Util` for utility classes
- Suffix scheduled jobs with `Schedule`
- Suffix `Action` for classes with `@InvocableMethod` annotations (eg. `AccountMergeAction`)
  - Always define human-friendly Labels and Descriptions (eg `Merge Accounts`, `This action attempts to automatically merge two account records`)
- Avoid "I" prefix for interface names (e.g., `PayableInterface` should be used instead of `IPayable` )
  - Preferably create Data Transfer Object classes instead of interfaces
- Follow best practices for "Composable Architecture" (Example below. Dedicated document forthcoming)
  - AccountRouter (With `@RestResource` methods)
  - AccountController (With `@AuraEnabled` methods)
  - AccountService
  - AccountRepository (Handles all CRUD operations)
  - Data Transfer Object classes
    - AccountCreateDTO
    - AccountUpdateDTO

## Validation Rules
- Use all-caps snake-case for Validation Rule names (e.g., `REQUIRE_CONTACT_METHOD`)
- Start with a verb describing the restriction:
  - `PREVENT_DUPLICATE_NAME`
  - `PREVENT_NULL_LASTNAME`
  - `REQUIRE_ROLE_ADMIN`

## Reports & Dashboards
- Use underscore (_) instead of spaces in report and dashboard names
- Start with the primary object name (e.g., "Opportunity_Pipeline_Summary")

## User Interface
- Use verb phrases for button and link names
- For custom labels, use all-caps snake-case `OBJECT_ACTION_PURPOSE` (e.g., `ACCOUNT_CREATE_ERROR`, `ACCOUNT_CREATE_SUCCESS`, `USER_SIGNIN_WELCOME`)

## Lightning Web Components (LWC)
- Use kebab-case for component names (e.g., "my-component")
- Use camelCase for properties and methods
- Suffix service components with "Service" (e.g., "dataService")
- Follow DRY & SOLID principles

## Flows
- Use PascalCase for flow names
- Do not include redundant information in the Flow Name and Label
- A single flow should be roughly analogous to a single Apex Method:
  - Name follows typical verb-noun conventions: (e.g., `CreateNewAccount`, `UpdateOpportunityStage`, `GetOpportunityProducts`)
  - Single-Responsibility
  - Reusable
  - Self-contained
- Flow variables should reflect their purpose and optimize for readability both within the flow editor AND in the flow debug logs. (Dedicated document forthcoming)
  - Record Variable (Single): `Account`
  - Record Variable (Collection): `Accounts`
  - Assignment:
    - Label: `Account`
    - API Name: `assignAccount`
  - Get Record:
    - Label: `Account` 
    - API Name: `getAccount`
  - Create Record:
    - Label: `Account`
    - API Name: `createAccount` 
  - Loop Records:
    - Label: `Accounts`
    - API Name: `loopAccounts`

## Page Layouts
- Use PascalCase for page layout names
- Avoid modifying Standard Page Layouts
- Include the object name and any specific use case (e.g., `AccountSalesLayout`, `ContactSupportLayout`)

## Flexipages
- Use PascalCase for Flexipage names
- Avoid modifying Standard Flexipages
- Include the purpose or app name (e.g., `AccountDetailPage`, `SalesConsoleHomePage`)

## Custom Settings
- Avoid using these. They are not CICD-friendly.
- Instead, rely on Custom Metadata Types and/or Custom Permissions where applicable

## Custom Metadata Types
- Use PascalCase for custom metadata type names
- Suffix with `Setting` or `Config` (e.g., `EmailServiceSetting`, `IntegrationConfig`)

## Custom Permissions
- Use PascalCase for custom permission names
- Start with a verb (e.g., "ViewConfidentialData", "EditClosedOpportunities")