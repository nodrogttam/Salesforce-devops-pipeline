# CLAUDE.md — Salesforce DevOps Pipeline

This file provides guidance for AI assistants (and developers) working in this repository.

## Project Overview

This is a **Salesforce DevOps Pipeline** project that manages Salesforce org metadata, automation, and CI/CD workflows using the Salesforce DX (SFDX) toolchain. The goal is to enable source-driven development, automated testing, and repeatable deployments across Salesforce environments (scratch orgs, sandboxes, production).

## Project Structure

```
Salesforce-devops-pipeline/
├── CLAUDE.md                  # This file — AI assistant guidance
├── sfdx-project.json          # Salesforce DX project configuration
├── package.json               # Node.js dependencies and scripts
├── .github/
│   └── workflows/             # GitHub Actions CI/CD pipelines
├── force-app/
│   └── main/
│       └── default/
│           ├── classes/        # Apex classes (.cls + .cls-meta.xml)
│           ├── triggers/       # Apex triggers (.trigger + .trigger-meta.xml)
│           ├── lwc/            # Lightning Web Components
│           ├── aura/           # Aura components (legacy)
│           ├── objects/        # Custom object and field definitions
│           ├── layouts/        # Page layouts
│           ├── flows/          # Flows and process automation
│           ├── permissionsets/ # Permission sets
│           ├── profiles/       # Profiles
│           ├── tabs/           # Custom tabs
│           ├── pages/          # Visualforce pages
│           └── staticresources/# Static resources
├── scripts/                   # Shell/Node scripts for automation
├── config/                    # Scratch org and environment configs
│   └── project-scratch-def.json
├── data/                      # Sample/seed data for scratch orgs
└── manifest/
    └── package.xml            # Metadata manifest for deployments
```

## Development Workflow

### Prerequisites

- **Salesforce CLI (sf/sfdx)** — primary tool for org interactions
- **Node.js** (LTS version) — for tooling and scripts
- **Git** — version control with feature-branch workflow

### Common Commands

| Command | Purpose |
|---|---|
| `sf org login web` | Authenticate to a Salesforce org |
| `sf org create scratch` | Create a scratch org from config |
| `sf project deploy start` | Deploy metadata to an org |
| `sf project retrieve start` | Retrieve metadata from an org |
| `sf apex run test` | Run Apex unit tests |
| `sf lightning generate component` | Scaffold a new LWC |
| `npm test` | Run local test suites |
| `npm run lint` | Run linting checks |

### Branch Strategy

- **main** — production-ready, deployable to production org
- **develop** — integration branch for sandbox validation
- **feature/*** — feature branches created from `develop`
- **hotfix/*** — critical fixes branched from `main`
- **claude/*** — AI-assisted development branches

Pull requests into `main` or `develop` should pass all CI checks before merging.

### Deployment Pipeline

1. **Push to feature branch** — triggers validation-only deployment against a scratch org or sandbox
2. **PR to develop** — runs full test suite, linting, and validation deployment
3. **PR to main** — runs all checks plus production validation deployment
4. **Merge to main** — triggers production deployment

## Code Conventions

### Apex (`.cls`, `.trigger`)

- Use **PascalCase** for class and trigger names (e.g., `AccountTriggerHandler`)
- Use **camelCase** for methods and variables
- Follow the **trigger handler pattern** — no logic in triggers, delegate to handler classes
- Every Apex class should have a corresponding test class with `@isTest` annotation
- Maintain **75%+ code coverage** (Salesforce minimum), aim for **90%+**
- Use `// TODO:` comments for incomplete work
- Bulkify all trigger logic — never assume single-record execution

### Lightning Web Components (LWC)

- Component folder names use **camelCase** (e.g., `accountList/`)
- HTML templates: keep declarative, minimize JS in templates
- JS controllers: use standard ES module patterns
- CSS: scope styles to the component, use SLDS (Salesforce Lightning Design System) tokens
- Write Jest tests for all LWC components in `__tests__/` directories

### Metadata & Configuration

- Always include `-meta.xml` files alongside source files
- Use **API version consistency** — all metadata should target the same API version declared in `sfdx-project.json`
- Permission sets over profiles — prefer permission sets for access control
- Never commit user-specific profile changes

### Testing

- **Apex tests**: located alongside classes or in a dedicated `test` folder, named `*Test.cls`
- **LWC Jest tests**: in `__tests__/` inside each component folder, named `*.test.js`
- **CI tests**: defined in `.github/workflows/` pipeline YAML
- Run `sf apex run test --code-coverage --result-format human` for Apex test execution
- Run `npx jest` or `npm test` for LWC unit tests

### Linting & Formatting

- **ESLint** with `@salesforce/eslint-config-lwc` for LWC JavaScript
- **Prettier** for consistent formatting across JS, HTML, CSS, and JSON
- **PMD** (or similar) for Apex static analysis
- Run `npm run lint` before committing

## Key Files Reference

| File | Purpose |
|---|---|
| `sfdx-project.json` | SFDX project config — package directories, API version, namespace |
| `package.json` | Node dependencies, scripts for linting/testing |
| `config/project-scratch-def.json` | Scratch org shape definition |
| `manifest/package.xml` | Metadata deployment manifest |
| `.github/workflows/*.yml` | CI/CD pipeline definitions |
| `.forceignore` | Files to exclude from sf CLI operations |
| `.gitignore` | Files to exclude from version control |
| `.prettierrc` | Prettier formatting configuration |
| `.eslintrc.json` | ESLint rules for LWC |

## AI Assistant Guidelines

When working in this repository:

1. **Read before writing** — always read existing files before making changes
2. **Respect metadata XML** — every Apex class, trigger, LWC, etc. requires a corresponding `-meta.xml` file with the correct API version
3. **Test coverage** — when adding or modifying Apex code, create or update test classes
4. **Bulkification** — all Apex trigger logic must handle bulk operations (200+ records)
5. **No hardcoded IDs** — never hardcode Salesforce record IDs, org IDs, or URLs
6. **Security** — follow CRUD/FLS checks in Apex, sanitize inputs in LWC, never expose sensitive data
7. **API version consistency** — match the API version in `sfdx-project.json` for all new metadata
8. **Commit granularity** — make focused commits; separate metadata changes from code changes when practical
9. **Package.xml** — update `manifest/package.xml` when adding new metadata types
10. **Governor limits** — be mindful of Salesforce governor limits (SOQL queries, DML statements, CPU time) in all Apex code
