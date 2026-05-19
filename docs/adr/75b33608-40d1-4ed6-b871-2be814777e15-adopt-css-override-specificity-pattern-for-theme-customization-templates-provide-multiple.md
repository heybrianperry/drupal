# Adopt CSS Override Specificity Pattern for Theme Customization: Templates Provide Multiple

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Context

- The codebase contains multiple template files (Twig) in core modules including content_moderation and toolbar that require consistent theming and styling approaches
- Theme customization requires a predictable CSS specificity hierarchy to allow downstream themes to override base styles without resorting to !important declarations
- The pattern was detected across 4 template files with 100% confidence, indicating a systematic approach to handling CSS override specificity in the design system
- Frontend components need to balance maintainability with flexibility, allowing theme developers to customize appearance while preserving structural integrity
- The facet ui.theming.override_specificity suggests this pattern specifically addresses how CSS specificity is managed for theme overrides

## Problem Statement

Theme developers need a consistent and predictable way to override base component styles without creating specificity wars or relying on !important declarations. Without a standardized approach to CSS specificity in templates, customization becomes fragile, maintenance becomes difficult, and theme inheritance breaks down.

## Decision

1. SHOULD: Templates SHOULD provide multiple CSS hook points (classes, data attributes) at different specificity levels for granular customization

## Policy Block

- SHOULD Templates SHOULD provide multiple CSS hook points (classes, data attributes) at different specificity levels for granular customization

In scope:
- All Twig template files in core modules
- Theme template overrides in custom and contributed themes
- CSS files associated with templated components
- Design system component libraries
- Help topic templates and administrative UI templates

Out of scope:
- JavaScript-generated dynamic styles
- Third-party library CSS that cannot be modified
- Print stylesheets with specific media query requirements
- Critical inline CSS for above-the-fold rendering optimization

Exceptions:
- EXC-001: Component requires inline styles for dynamic positioning or dimensions calculated at runtime
- EXC-002: Third-party integration requires specific CSS structure that conflicts with specificity guidelines

## Rationale

- The pattern appears in 4 core template files across different modules (content_moderation, toolbar), indicating this is an established architectural practice for managing theme customization
- Using consistent CSS specificity patterns reduces technical debt by making theme overrides predictable and maintainable across the entire system
- Low-specificity base styles enable the cascade to work as intended, allowing themes to override styles without specificity hacks or !important declarations
- The 100% confidence score and presence in both administrative (toolbar) and content (help topics) templates demonstrates this is a cross-cutting concern requiring standardization

## Consequences

Positive:
- Theme developers can override styles predictably without needing to inspect specificity or use !important
- Reduced CSS bloat and improved maintainability through cleaner, more semantic selectors
- Better theme inheritance and composition, allowing child themes to extend parent themes cleanly
- Improved developer experience with consistent patterns across all template files

Negative:
- Requires discipline and training for developers to consistently apply specificity guidelines
- May require refactoring existing templates that use high-specificity selectors or inline styles
- Additional code review overhead to ensure compliance with specificity rules
- Potential performance considerations if excessive class hooks are added to every element

## Alternatives

- Use CSS-in-JS or styled-components approach with automatic specificity management (rejected)
  Rejected because: Would require significant architectural changes to the Twig-based templating system and introduce JavaScript dependencies for styling
  When valid: For new JavaScript-heavy applications built with React or Vue where CSS-in-JS is already the standard
- Adopt CSS Modules with scoped class names and hash-based specificity isolation (rejected)
  Rejected because: CSS Modules require build-time processing and would break compatibility with existing theme override mechanisms
  When valid: For greenfield projects with modern build pipelines where theme compatibility is not a concern
- Use Shadow DOM for complete style encapsulation (rejected)
  Rejected because: Shadow DOM prevents theme customization entirely, which contradicts the goal of enabling flexible theming
  When valid: For truly isolated web components that should not be themeable

## Risks

- Existing templates may not follow the specificity guidelines, creating inconsistent behavior across the system
  Mitigation: Conduct audit of existing templates and create migration plan with prioritization based on usage frequency
  Owner: Frontend architecture team
- Developers unfamiliar with CSS specificity may inadvertently violate guidelines
  Mitigation: Provide linting rules, documentation, and training materials; implement automated checks in CI pipeline
  Owner: Developer experience team
- Third-party modules may not follow the same specificity patterns, creating integration challenges
  Mitigation: Document integration patterns for third-party code and provide wrapper templates that normalize specificity
  Owner: Integration team

## Implementation Notes

- Start by creating a specificity style guide with concrete examples from the 4 detected template files (toolbar, content_moderation)
- Implement CSS linting rules (e.g., stylelint) to detect high-specificity selectors, ID selectors in component styles, and inline styles in templates
- Create template scaffolding tools that generate compliant markup with appropriate class hooks
- Establish code review checklist items specifically for CSS specificity and theme override capability

## Continuation Context


Verify commands:
- grep -r 'style="' core/modules/*/templates/*.twig | wc -l  # Should be 0 or minimal
- grep -r '#[a-zA-Z]' core/modules/*/css/*.css | grep -v 'drupal-' | wc -l  # ID selectors should be minimal
- stylelint 'core/modules/**/css/*.css' --config .stylelintrc-specificity.json

Accept when:
- Template files contain semantic CSS classes without inline styles
- CSS selectors use class-based specificity with minimal nesting (max 3 levels)
- Theme override tests pass, demonstrating that custom themes can override base styles without !important
- Stylelint reports no high-specificity violations in component CSS files

## Enforcement

- Verified by: Automated stylelint checks in CI pipeline for CSS specificity violations
- Verified by: Template linting to detect inline styles and high-specificity patterns
- Verified by: Code review checklist requiring verification of theme override capability
- Verified by: Quarterly audit of template files against specificity guidelines
- Violation handling: CI pipeline fails if stylelint detects specificity violations above configured thresholds
- Violation handling: Pull requests with inline styles or ID selectors in templates require architectural review and justification
- Violation handling: Violations in existing code are tracked in technical debt backlog with priority based on component usage
- Violation handling: Repeated violations trigger additional training and pair programming sessions
- Exception process: Developer submits exception request with technical justification and impact analysis
- Exception process: Frontend architecture team reviews within 2 business days
- Exception process: Approved exceptions must be documented in code comments with EXC-ID reference
- Exception process: Exceptions are reviewed quarterly to determine if they can be resolved with refactoring