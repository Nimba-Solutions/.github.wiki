# Introduction

Well-crafted commit messages are essential for maintaining a clear project history and enabling effective collaboration. They serve as a permanent record of what changes were made and why, making them crucial for debugging, code reviews, and project maintenance. In more sophisticated implementations, commit messages can also be used to automate the generation of high quality release notes, trigger specific CI/CD workflows based on commit patterns, and more!

> [!TIP]
> Commit your work frequently! Small, focused commits are much easier to review, debug, and if necessary, revert. While large commits might feel more efficient, they often combine multiple logical changes, making it harder to track down issues or understand the evolution of the codebase. Don't worry about having too many commits - they can always be consolidated ("squashed") later if needed.

# Recommended Conventions
- Begin with a capital letter
- Don't end with a period
- Be specific but concise
- Use the "imperative mood" ("Add", "Fix", "Change") rather than past tense ("Added", "Fixed", "Changed")... 
  - One helpful strategy is to try to more or less finish the statement `This commit will  <your message>`, e.g.:
    - _This commit will..._ `Improve validation in the Account Service flow`
    - _This commit will..._ `Introduce some personalization options to our Vendor Partner Portal`
    - _This commit will..._ `Increase test coverage`
    - _This commit will..._ `Add CustomJunctionObject__c for more robust reporting`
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