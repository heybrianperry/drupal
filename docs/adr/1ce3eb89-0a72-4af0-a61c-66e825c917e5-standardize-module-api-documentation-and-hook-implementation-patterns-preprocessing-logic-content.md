# Standardize Module API Documentation and Hook Implementation Patterns: Preprocessing Logic Content

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Context

- The codebase contains multiple module implementations with API documentation files (*.api.php) and preprocessing hooks that follow consistent patterns across content_moderation, file, toolbar, and locale modules
- Module developers need standardized approaches for documenting hooks, implementing preprocessing logic, and managing post-update functions to ensure consistency across the framework
- The pattern appears in core modules handling diverse functionality (content moderation, file management, UI toolbars, localization), suggesting a framework-wide architectural convention
- Maintaining consistent module structure and API documentation patterns reduces cognitive load for developers working across different modules and improves maintainability

## Problem Statement

Without standardized patterns for module API documentation, hook implementations, and preprocessing logic, the codebase risks inconsistent module structures that make it difficult for developers to understand, extend, and maintain module functionality across the framework.

## Decision

1. MUST: Preprocessing logic for content manipulation MUST be encapsulated in dedicated service classes or hook implementations rather than scattered across multiple files

## Policy Block

- MUST Preprocessing logic for content manipulation MUST be encapsulated in dedicated service classes or hook implementations rather than scattered across multiple files

In scope:
- All core modules in the core/modules/ directory
- Contributed modules following Drupal coding standards
- Custom modules implementing hooks or providing APIs
- Module preprocessing logic and content manipulation functions
- Post-update hook implementations for database updates

Out of scope:
- Theme preprocessing functions (covered by theme layer conventions)
- Third-party library integrations that don't follow Drupal module patterns
- Legacy modules not yet refactored to modern standards
- Test modules used exclusively for automated testing

Exceptions:
- EXC-001: Module is a minimal bridge module with no hooks or APIs to document
- EXC-002: Module is deprecated and scheduled for removal in next major version

## Rationale

- The pattern was detected across 4 distinct core modules (content_moderation, file, toolbar, locale) with 78.20% confidence, indicating a well-established architectural convention
- Consistent module structure patterns reduce onboarding time for new developers and make cross-module refactoring more predictable
- Dedicated API documentation files serve as both developer reference and living documentation that stays synchronized with code
- Separating preprocessing logic into dedicated classes and post-update functions into specific files improves code organization and testability

## Consequences

Positive:
- Developers can quickly locate API documentation and understand available hooks without reading implementation code
- Consistent file organization makes automated tooling and static analysis more effective
- New module developers have clear templates to follow when creating modules
- Code review becomes more efficient with standardized patterns to validate against

Negative:
- Additional files (*.api.php, *.post_update.php) increase the number of files per module
- Developers must maintain documentation in sync with implementation, creating potential for drift
- Refactoring existing modules to match these patterns requires significant effort
- Strict adherence may feel bureaucratic for very simple modules with minimal functionality

## Alternatives

- Embed API documentation directly in implementation files using docblocks only (rejected)
  Rejected because: Makes API discovery harder as developers must read through implementation code; doesn't provide centralized reference for all module hooks
  When valid: For very small modules with 1-2 hooks where a separate file would be overkill
- Use external documentation systems (wiki, separate docs repository) for API documentation (rejected)
  Rejected because: Creates synchronization problems between code and documentation; external docs tend to become stale and outdated
  When valid: For high-level architectural documentation that spans multiple modules
- Generate API documentation automatically from code annotations using tools like phpDocumentor (deferred)
  Rejected because: Could complement but not replace *.api.php files; requires additional tooling infrastructure
  When valid: As a supplementary approach for generating comprehensive API reference sites

## Risks

- Documentation drift where *.api.php files become outdated as implementation evolves
  Mitigation: Include API documentation validation in code review checklists; consider automated tests that verify documented hooks exist
  Owner: Module maintainers and code reviewers
- Inconsistent interpretation of what constitutes sufficient API documentation across different modules
  Mitigation: Provide clear examples and templates in developer documentation; establish minimum documentation standards
  Owner: Architecture team
- Resistance from developers who view additional documentation files as overhead
  Mitigation: Demonstrate value through improved developer experience metrics; provide tooling to generate boilerplate
  Owner: Engineering team leadership

## Implementation Notes

- Create module scaffolding templates that include *.api.php and *.post_update.php file stubs to make compliance easier
- Establish a standard format for API documentation with sections for hook name, parameters, return values, and usage examples
- Use automated linting tools to detect modules missing required API documentation files
- Provide migration guides for refactoring existing modules to match these patterns incrementally

## Continuation Context


Verify commands:
- find core/modules/*/src -name '*Preprocess.php' -o -name '*ContentPreprocess.php' | wc -l
- find core/modules -name '*.api.php' | xargs grep -l '@file' | wc -l
- find core/modules -name '*.post_update.php' | xargs grep -l 'function.*post_update' | wc -l

Accept when:
- All modules with hooks have corresponding *.api.php files with @file docblocks
- Preprocessing logic is encapsulated in dedicated classes in the src/ directory
- Post-update functions are consistently placed in *.post_update.php files following naming conventions

## Enforcement

- Verified by: Automated static analysis tools checking for presence of *.api.php files in modules with hooks
- Verified by: Code review checklist items verifying API documentation completeness
- Verified by: CI pipeline checks validating file naming conventions and structure
- Violation handling: Code review feedback requesting addition of missing API documentation files
- Violation handling: CI pipeline warnings for modules missing expected documentation files
- Violation handling: Architecture review required for modules that cannot comply with standard patterns
- Exception process: Submit exception request to module maintainer with justification
- Exception process: Document exception rationale in module README.md or ARCHITECTURE.md
- Exception process: Review exceptions during major version planning to determine if patterns should be updated