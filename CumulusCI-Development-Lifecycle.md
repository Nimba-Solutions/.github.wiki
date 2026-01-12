# CumulusCI Development Lifecycle

This document illustrates the typical development lifecycle when using CumulusCI for Salesforce development.

## Contents

1. [Feature Development](https://claude.ai/chat/427a67cb-aea7-494c-a738-065ee7f3a693#1-feature-development)
2. [Testing & Quality Assurance](https://claude.ai/chat/427a67cb-aea7-494c-a738-065ee7f3a693#2-testing--quality-assurance)
3. [Code Review & Integration](https://claude.ai/chat/427a67cb-aea7-494c-a738-065ee7f3a693#3-code-review--integration)
4. [Release & Packaging](https://claude.ai/chat/427a67cb-aea7-494c-a738-065ee7f3a693#4-release--packaging)
5. [Continuous Delivery](https://claude.ai/chat/427a67cb-aea7-494c-a738-065ee7f3a693#5-continuous-delivery)

---

## 1. Feature Development

Scratch org creation, the develop-retrieve-commit loop, and cleanup.

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Developer
    participant CCI as CumulusCI
    participant DevHub as Dev Hub
    participant Scratch as Scratch Org

    Dev->>Dev: Create feature branch

    Dev->>CCI: Create dev org
    CCI->>DevHub: Provision scratch org
    DevHub-->>Scratch: Org created
    CCI->>Scratch: Deploy & configure
    CCI-->>Dev: Org ready

    loop Development Iteration
        Dev->>Scratch: Make changes in org
        Dev->>CCI: Retrieve changes
        CCI->>Scratch: Pull metadata
        CCI-->>Dev: Local source updated
        Dev->>Dev: Commit changes
    end

    Dev->>CCI: Delete scratch org
    CCI-->>Dev: Cleanup complete
```

---

## 2. Testing & Quality Assurance

Running the `ci_feature` flow with Apex tests and Robot Framework browser testing.

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Developer
    participant CCI as CumulusCI
    participant DevHub as Dev Hub
    participant QA as QA Scratch Org

    Dev->>CCI: Run QA flow
    CCI->>DevHub: Provision scratch org
    DevHub-->>QA: Org created

    rect rgba(65, 105, 225, 0.25)
        Note over CCI,QA: Test Execution
        CCI->>QA: Deploy source
        CCI->>QA: Run Apex tests
        QA-->>CCI: Test results
        CCI->>QA: Run Robot tests
        QA-->>CCI: UI test results
    end

    CCI->>DevHub: Delete scratch org
    CCI-->>Dev: QA complete
```

---

## 3. Code Review & Integration

Pull request workflows, automated CI checks, and merging to main.

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Developer
    participant GitHub as GitHub
    participant CI as CI System
    participant CCI as CumulusCI

    Dev->>GitHub: Open Pull Request
    GitHub->>CI: Trigger CI

    rect rgba(65, 105, 225, 0.25)
        Note over CI,CCI: Automated Testing
        CI->>CCI: Run CI flow
        CCI-->>CI: Test results
    end

    CI->>GitHub: Post status
    GitHub-->>Dev: PR status updated

    rect rgba(210, 105, 30, 0.25)
        Note over Dev,GitHub: Review Process
        Dev->>GitHub: Address feedback
        GitHub->>CI: Re-run CI
        CI-->>GitHub: Updated status
    end

    rect rgba(34, 139, 34, 0.25)
        Note over Dev,GitHub: Merge
        Dev->>GitHub: Merge to main
        GitHub->>CI: Run integration tests
        CI-->>GitHub: Main branch verified ✓
    end
```

---

## 4. Release & Packaging

Beta and production 2GP package creation and GitHub release management.

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Developer
    participant CCI as CumulusCI
    participant DevHub as Dev Hub
    participant GitHub as GitHub

    rect rgba(210, 105, 30, 0.25)
        Note over Dev,GitHub: Beta Release
        Dev->>CCI: Create beta package
        CCI->>DevHub: Build package version
        DevHub-->>CCI: Version created
        CCI->>GitHub: Create prerelease
        CCI-->>Dev: Beta ready
    end

    rect rgba(65, 105, 225, 0.25)
        Note over Dev,DevHub: Validation
        Dev->>CCI: Test beta package
        CCI-->>Dev: Validation passed
    end

    rect rgba(34, 139, 34, 0.25)
        Note over Dev,GitHub: Production Release
        Dev->>CCI: Promote to production
        CCI->>DevHub: Promote version
        CCI->>GitHub: Mark as stable release
        CCI-->>Dev: Production release complete
    end
```

---

## 5. Continuous Delivery

Installing packages to target orgs with post-install configuration.

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Developer
    participant CCI as CumulusCI
    participant GitHub as GitHub
    participant Target as Target Org

    rect rgba(65, 105, 225, 0.25)
        Note over Dev,Target: Planning
        Dev->>CCI: Check installed versions
        CCI->>Target: Query packages
        CCI-->>Dev: Current state
        Dev->>GitHub: Identify target version
    end

    rect rgba(210, 105, 30, 0.25)
        Note over Dev,Target: Installation
        Dev->>CCI: Run install flow
        CCI->>Target: Install/upgrade package
        Target-->>CCI: Installation complete
    end

    rect rgba(34, 139, 34, 0.25)
        Note over CCI,Target: Configuration
        CCI->>Target: Post-install setup
        CCI-->>Dev: Deployment complete ✓
    end
```