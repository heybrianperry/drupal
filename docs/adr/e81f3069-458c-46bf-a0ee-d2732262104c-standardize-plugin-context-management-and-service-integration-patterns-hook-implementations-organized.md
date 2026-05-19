# Standardize Plugin Context Management and Service Integration Patterns: Hook Implementations Organized

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase demonstrates a consistent pattern of plugin context management through specialized repository and handler classes, particularly in core plugin architecture (LazyContextRepository, EntityContext, ContextHandler)
- Multiple modules (content_moderation, locale, toolbar, file) implement service-oriented architectures with dependency injection and hook-based extension points
- Test modules and controllers follow established patterns for database interaction, service consumption, and hook implementation that mirror production code structure
- The pattern spans 58 files with 80.44% confidence, indicating a well-established architectural convention across core and contributed modules
- Public API contracts are consistently exposed through typed interfaces, service containers, and standardized context handling mechanisms

## Problem Statement

Without standardized patterns for plugin context management, service integration, and public API contracts, modules risk inconsistent dependency injection practices, fragmented context handling, and unpredictable extension mechanisms that complicate maintenance and interoperability across the framework.

## Decision

1. SHOULD: Hook implementations SHOULD be organized into dedicated Hook classes (e.g., DatabaseTestHooks, ToolbarTestHooks) rather than procedural hook functions

## Policy Block

- SHOULD Hook implementations SHOULD be organized into dedicated Hook classes (e.g., DatabaseTestHooks, ToolbarTestHooks) rather than procedural hook functions

In scope:
- All core plugin system components and context management classes
- Service definitions in *.services.yml files across all modules
- Hook implementations in both procedural .module files and Hook classes
- Entity handlers and moderation-related service classes
- Test modules that validate plugin and service integration patterns

Out of scope:
- Third-party library integration patterns outside the Drupal service container
- Legacy procedural code scheduled for deprecation
- Frontend JavaScript service patterns and dependency management
- Database schema definitions and migration patterns

Exceptions:
- EXC-001: Legacy modules undergoing gradual migration to service-oriented architecture
- EXC-002: Performance-critical paths where lazy-loading introduces unacceptable latency

## Rationale

- The pattern appears consistently across 58 files with 80.44% confidence, demonstrating proven architectural stability and community acceptance
- Centralized context management through repository classes enables lazy-loading, caching, and consistent context resolution across diverse plugin types
- Service container integration with constructor injection provides testability, loose coupling, and clear dependency graphs
- Typed interfaces and public API contracts reduce integration errors and provide IDE support for developers consuming these services
- Hook class organization improves discoverability, type safety, and aligns with modern PHP object-oriented practices

## Consequences

Positive:
- Improved testability through dependency injection and mockable service interfaces
- Reduced coupling between modules through standardized context and service contracts
- Enhanced developer experience with IDE autocomplete and type checking for public APIs
- Consistent patterns across modules reduce cognitive load and onboarding time for new contributors
- Lazy-loading context repositories improve performance by deferring expensive operations until needed

Negative:
- Increased initial complexity for simple modules that must adopt service container patterns
- Additional boilerplate code required for service definitions and context repository setup
- Learning curve for developers transitioning from procedural hook patterns to object-oriented Hook classes
- Potential over-engineering risk for modules with minimal context or service requirements

## Alternatives

- Continue with procedural hook-based architecture without service container integration (rejected)
  Rejected because: Procedural patterns lack testability, type safety, and dependency management capabilities required for modern PHP applications
  When valid: Only for legacy compatibility layers during migration periods
- Adopt a microservices architecture with separate service boundaries for each module (rejected)
  Rejected because: Introduces network latency, deployment complexity, and operational overhead inappropriate for a monolithic CMS framework
  When valid: For large-scale enterprise deployments with dedicated DevOps teams and specific scalability requirements
- Implement a hybrid approach allowing both procedural and service-oriented patterns (deferred)
  Rejected because: null
  When valid: During transition periods with clear deprecation timelines and migration documentation

## Risks

- Service container configuration errors may cause runtime failures that are difficult to debug
  Mitigation: Implement container compilation validation, comprehensive error messages, and development-mode service verification tools
  Owner: Core framework team
- Lazy-loading context repositories may introduce subtle timing bugs or circular dependency issues
  Mitigation: Establish clear context resolution ordering, implement circular dependency detection, and provide debugging tools for context chains
  Owner: Plugin system maintainers
- Inconsistent adoption across contributed modules may fragment the ecosystem
  Mitigation: Provide migration guides, automated refactoring tools, and deprecation notices for legacy patterns with clear timelines
  Owner: Community documentation team

## Implementation Notes

- Start by identifying all plugin types that require context and create corresponding context repository classes extending base abstractions
- Convert procedural hook implementations to Hook classes incrementally, prioritizing high-traffic hooks and those with complex logic
- Define service dependencies explicitly in *.services.yml files with tags for discovery and proper ordering
- Use type hints and return type declarations consistently across all public API methods to enable static analysis
- Implement comprehensive unit tests for context repositories and service classes to validate dependency injection and context resolution
- Document public API contracts with @api annotations and maintain changelog entries for interface modifications

## Continuation Context


Verify commands:
- grep -r 'class.*Repository' core/lib/Drupal/Core/Plugin/Context/ | grep -c 'LazyContextRepository\|EntityContext'
- find core/modules -name '*.services.yml' -exec grep -l 'class:' {} \; | wc -l
- grep -r 'class.*Hooks' core/modules/*/src/Hook/ | wc -l
- php -l core/lib/Drupal/Core/Plugin/Context/*.php && echo 'Syntax valid'

Accept when:
- Context repository classes are present in core plugin system with lazy-loading implementation
- Service definitions exist across modules with explicit dependency declarations
- Hook classes are organized in dedicated Hook namespaces with object-oriented implementations
- All PHP files in plugin context directories pass syntax validation

## Enforcement

- Verified by: Automated code review tools checking for service container registration patterns
- Verified by: Static analysis tools (PHPStan, Psalm) validating type declarations and interface compliance
- Verified by: CI pipeline tests verifying context repository functionality and service injection
- Verified by: Manual architecture review for new modules and significant refactoring efforts
- Violation handling: CI pipeline failures block merge for missing service definitions or type declarations
- Violation handling: Code review feedback requires refactoring to align with established patterns
- Violation handling: Deprecation notices issued for legacy procedural patterns with migration timeline
- Violation handling: Documentation updates required for any approved exceptions with justification
- Exception process: Submit exception request to architecture review board with technical justification
- Exception process: Provide evidence of performance benchmarks or migration constraints
- Exception process: Document approved exceptions in module README with expiration date or conditions
- Exception process: Include migration plan for temporary exceptions with quarterly review checkpoints