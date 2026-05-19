# Establish API Documentation Standards for Public/External APIs: Public Functions Hooks

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ACTIVE for all public and external API development, including module APIs, hooks, and post-update functions. All developers creating or modifying public APIs must follow these documentation standards.

## Context

- Public and external APIs serve as integration points for third-party developers, module maintainers, and system integrators who need clear contracts and documentation
- The codebase contains API documentation files (*.api.php) and post-update hooks that define public interfaces for locale management and file handling operations
- Without standardized documentation patterns, API consumers face inconsistent documentation quality, unclear usage patterns, and difficulty understanding hook implementations
- The pattern was detected across locale.api.php and file.post_update.php files, indicating a governance need for API documentation standards in module-level public interfaces

## Problem Statement

Public and external APIs lack consistent documentation standards, leading to poor developer experience, integration difficulties, and maintenance challenges. API consumers cannot reliably understand interface contracts, parameter requirements, return values, or usage patterns without standardized documentation approaches.

## Decision

1. MUST: All public API functions, hooks, and interfaces MUST be documented in dedicated *.api.php files or inline PHPDoc blocks following Drupal documentation standards

## Policy Block

- MUST All public API functions, hooks, and interfaces MUST be documented in dedicated *.api.php files or inline PHPDoc blocks following Drupal documentation standards

In scope:
- All *.api.php files defining module hooks and public interfaces
- Post-update functions in *.post_update.php files
- Public API classes, interfaces, and traits exposed to external consumers
- Hook definitions and implementations intended for third-party module integration
- Database schema update functions and migration hooks

Out of scope:
- Internal private functions and methods not exposed as public APIs
- Test fixtures and mock implementations
- Temporary or experimental APIs marked as internal-only
- Third-party library documentation (governed by upstream projects)

Exceptions:
- EXC-001: Legacy APIs with existing external documentation in official handbooks or guides
- EXC-002: Deprecated APIs scheduled for removal within one release cycle

## Rationale

- The pattern detection identified API documentation files across locale and file modules with 72.50% confidence, indicating an established but inconsistently applied documentation practice
- Standardizing API documentation improves developer experience, reduces integration errors, and accelerates third-party development by providing clear interface contracts
- Dedicated *.api.php files and structured post-update documentation enable automated documentation generation and API discovery tools
- Consistent documentation patterns reduce maintenance burden by making API changes more visible and trackable across releases

## Consequences

Positive:
- Improved developer experience for third-party integrators with clear, consistent API documentation
- Reduced support burden through self-service documentation and clear usage examples
- Better API discoverability through standardized documentation patterns that enable automated tooling
- Easier maintenance and refactoring with well-documented interface contracts and change tracking

Negative:
- Additional documentation overhead for developers creating or modifying public APIs
- Potential documentation drift if not maintained alongside code changes
- Initial effort required to document existing undocumented or poorly documented APIs
- Enforcement requires code review discipline and potentially automated validation tooling

## Alternatives

- Rely solely on inline PHPDoc comments without dedicated *.api.php files (rejected)
  Rejected because: Inline documentation alone lacks discoverability and makes it difficult to provide comprehensive hook documentation, usage examples, and architectural context that *.api.php files enable
  When valid: May be acceptable for simple internal APIs with limited scope
- Maintain API documentation exclusively in external wikis or handbook pages (rejected)
  Rejected because: External documentation easily becomes outdated and disconnected from code, lacks version control integration, and creates friction for developers who need documentation during development
  When valid: Useful as supplementary high-level guides but not as primary API reference
- Generate documentation automatically from type hints and signatures only (rejected)
  Rejected because: Auto-generated documentation lacks context, usage examples, and semantic meaning that human-written documentation provides, resulting in technically accurate but practically unhelpful documentation
  When valid: Can supplement human-written documentation for basic reference material

## Risks

- Documentation becomes outdated as code evolves, leading to misleading or incorrect API documentation
  Mitigation: Implement automated checks that flag API changes without corresponding documentation updates, include documentation review as mandatory code review checkpoint
  Owner: Engineering team and code reviewers
- Inconsistent documentation quality across different modules and maintainers
  Mitigation: Provide documentation templates, style guides, and examples; conduct periodic documentation audits; integrate documentation quality into code review standards
  Owner: Technical documentation team and module maintainers
- Developer resistance due to perceived documentation overhead
  Mitigation: Provide tooling support for documentation generation scaffolding, demonstrate value through improved integration success rates, recognize high-quality documentation in team reviews
  Owner: Engineering leadership and developer advocates

## Implementation Notes

- Create documentation templates for *.api.php files and post-update functions that developers can copy and customize
- Integrate documentation validation into CI pipelines to check for missing PHPDoc blocks on public functions
- Establish a documentation style guide covering parameter descriptions, return value formats, example code structure, and deprecation notice patterns
- Provide training and examples showing how to document hooks, event systems, and complex integration patterns effectively

## Continuation Context


Verify commands:
- grep -r "*.api.php" core/modules/*/  # Verify presence of API documentation files
- phpcs --standard=Drupal --sniffs=Drupal.Commenting.FunctionComment core/modules/  # Check PHPDoc compliance
- find core/modules -name "*.post_update.php" -exec grep -L "@param\|@return" {} \;  # Find undocumented post-update functions

Accept when:
- All public API functions in *.api.php files contain complete PHPDoc blocks with @param, @return, and usage examples
- Post-update functions include documentation describing their purpose, affected entities, and any breaking changes
- Code review checklist includes verification of API documentation completeness and quality
- Automated documentation validation passes in CI pipeline without warnings for public API files

## Enforcement

- Verified by: Automated PHPDoc validation in CI pipeline using PHP_CodeSniffer with Drupal coding standards
- Verified by: Mandatory code review checklist item for API documentation completeness
- Verified by: Periodic documentation audits by technical documentation team
- Verified by: API documentation coverage reports generated during build process
- Violation handling: CI pipeline fails if public API functions lack required PHPDoc blocks
- Violation handling: Code review blocks merge if API documentation is incomplete or missing
- Violation handling: Documentation debt tracked as technical debt items in project backlog
- Violation handling: Repeated violations trigger escalation to technical lead for remediation plan
- Exception process: Developer submits exception request to technical lead with justification
- Exception process: Exception requires documentation of alternative documentation location or timeline for completion
- Exception process: Approved exceptions tracked in ADR exceptions log with review date
- Exception process: Exceptions reviewed quarterly to ensure they remain valid and necessary