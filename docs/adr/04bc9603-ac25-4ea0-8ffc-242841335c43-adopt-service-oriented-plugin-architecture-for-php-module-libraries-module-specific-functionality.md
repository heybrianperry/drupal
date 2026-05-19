# Adopt Service-Oriented Plugin Architecture for PHP Module Libraries: Module Specific Functionality

Status: proposed
Date: 2025-01-17
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ACTIVE for all PHP module and library development within the Drupal framework ecosystem. It governs the architectural patterns for plugin systems, service containers, and modular library organization.

## Context

- The codebase contains 52 files exhibiting a consistent pattern of service-oriented plugin architecture, primarily within Drupal core and module libraries
- Evidence shows extensive use of plugin context management (LazyContextRepository, EntityContext, ContextHandler), locale file management, content moderation handlers, and database testing infrastructure
- The pattern signature (1c4ad201f242642445a08610bc2d4cd4) indicates a mature, established architectural approach with 79.72% confidence across the detected files
- The architecture supports extensibility through plugin systems, dependency injection containers, and hook-based event systems typical of modern PHP frameworks
- Files are organized in namespace hierarchies following PSR-4 autoloading standards, with clear separation between core libraries, modules, and test infrastructure

## Problem Statement

PHP applications require a scalable, maintainable approach to organizing libraries and modules that supports extensibility, testability, and loose coupling. Without a consistent architectural pattern, codebases suffer from tight coupling, difficult testing, poor reusability, and challenges in extending functionality without modifying core code. The system needs a standardized approach to plugin management, service registration, context handling, and module organization that enables independent development and testing of components.

## Decision

1. SHOULD: Module-specific functionality SHOULD be encapsulated in dedicated handler classes (e.g., ModerationHandler, TaxonomyTermModerationHandler) rather than scattered across procedural code

## Policy Block

- SHOULD Module-specific functionality SHOULD be encapsulated in dedicated handler classes (e.g., ModerationHandler, TaxonomyTermModerationHandler) rather than scattered across procedural code

In scope:
- All PHP libraries and modules within the Drupal framework ecosystem
- Plugin systems, service containers, and dependency injection implementations
- Context management and handler classes for entity operations
- File management abstractions and locale handling
- Hook implementations and event subscriber patterns
- Test modules and database testing infrastructure

Out of scope:
- Frontend JavaScript module organization (covered by separate ADRs)
- Database schema definitions and migration scripts
- Configuration management and YAML structure
- Theme layer and template organization
- Third-party vendor libraries managed via Composer

Exceptions:
- EXC-001: Legacy modules undergoing gradual migration to service-oriented architecture
- EXC-002: Performance-critical code paths where lazy loading introduces unacceptable latency

## Rationale

- The pattern detection identified 52 files with 79.72% confidence exhibiting consistent service-oriented plugin architecture, indicating this is an established and proven approach within the codebase
- Service-oriented architecture with dependency injection enables loose coupling, making components independently testable and reducing the cost of change when requirements evolve
- Plugin systems with lazy loading patterns optimize resource utilization by deferring expensive instantiation until components are actually needed, improving application startup time and memory efficiency
- Organizing code into namespace hierarchies with clear handler classes and hook implementations improves code discoverability, maintainability, and enables multiple developers to work on different modules without conflicts
- The evidence shows this pattern successfully supports complex functionality including content moderation, locale management, and plugin context handling, demonstrating its scalability and flexibility

## Consequences

Positive:
- Improved testability through dependency injection, enabling unit tests to mock dependencies and test components in isolation
- Enhanced extensibility via plugin systems, allowing new functionality to be added without modifying core code
- Better code organization with clear namespace hierarchies and handler classes, improving developer productivity and reducing onboarding time
- Reduced memory footprint and faster initialization through lazy loading patterns, improving application performance
- Stronger separation of concerns with dedicated classes for specific responsibilities, reducing coupling and improving maintainability

Negative:
- Increased complexity for simple use cases, requiring understanding of service containers, plugin managers, and dependency injection patterns
- Additional boilerplate code needed for service registration, plugin definitions, and interface implementations
- Potential performance overhead from service container resolution and plugin discovery, though mitigated by caching strategies
- Steeper learning curve for developers unfamiliar with service-oriented architecture and dependency injection principles
- More files and classes to navigate, which can be overwhelming for newcomers to the codebase

## Alternatives

- Procedural architecture with global functions and direct instantiation (rejected)
  Rejected because: Procedural approach leads to tight coupling, difficult testing, and poor code reusability. The evidence shows the codebase has moved away from this pattern toward service-oriented architecture for good reasons.
  When valid: Only appropriate for simple scripts or one-off utilities that don't require testing or extensibility
- Monolithic module architecture with all functionality in single classes (rejected)
  Rejected because: Monolithic classes violate single responsibility principle, become difficult to test and maintain, and create merge conflicts in team environments. The handler pattern shown in evidence provides better separation.
  When valid: Never recommended for production code; only acceptable for proof-of-concept prototypes
- Microservices architecture with separate service boundaries (deferred)
  Rejected because: Not rejected but deferred; microservices add deployment complexity and network latency. Current plugin architecture provides modularity benefits without distributed system overhead.
  When valid: Consider for future scaling needs when independent deployment and scaling of modules becomes necessary

## Risks

- Service container configuration errors may cause runtime failures that are difficult to debug, especially with circular dependencies or missing service definitions
  Mitigation: Implement comprehensive service container validation in CI pipeline, use static analysis tools to detect configuration issues, and provide clear error messages with resolution guidance
  Owner: Engineering team - Platform Architecture
- Plugin discovery overhead may impact performance if not properly cached, especially with large numbers of plugins
  Mitigation: Implement aggressive caching of plugin definitions, use lazy loading patterns consistently, and monitor plugin discovery performance in production with APM tools
  Owner: Engineering team - Performance
- Inconsistent adoption across modules may create architectural fragmentation, with some modules using service-oriented patterns and others using procedural approaches
  Mitigation: Establish clear coding standards, provide migration guides and examples, conduct architecture reviews for new modules, and gradually refactor legacy code
  Owner: Engineering team - Architecture Review Board

## Implementation Notes

- Start by defining service interfaces in core libraries, then implement concrete services in modules. Use dependency injection to wire services together in service container configuration files.
- For plugin systems, create plugin manager services that handle discovery, instantiation, and caching. Implement lazy loading by deferring plugin instantiation until the plugin is actually invoked.
- Organize code following PSR-4 namespace conventions: core libraries in /core/lib, module code in /modules/{module}/src, and test code in /modules/{module}/tests. Use autoloading to eliminate manual require statements.
- When creating handler classes, extend base handler classes where available and override specific methods. Register handlers as services and inject dependencies through constructor parameters.
- For hook implementations, create dedicated Hook classes in the module's Hook namespace and use the hook discovery system to automatically register hooks. This improves IDE support and makes hooks easier to find.
- Use context objects (e.g., EntityContext) to pass contextual information between components rather than relying on global state or static methods. This improves testability and reduces hidden dependencies.

## Continuation Context


Verify commands:
- grep -r 'class.*Repository' --include='*.php' | grep -v 'test' | wc -l
- grep -r 'class.*Handler' --include='*.php' | grep -v 'test' | wc -l
- grep -r 'namespace.*\\Plugin\\' --include='*.php' | wc -l
- find . -name 'services.yml' -o -name '*.services.yml' | wc -l
- grep -r 'use.*\\DependencyInjection\\' --include='*.php' | wc -l

Accept when:
- At least 80% of module classes use dependency injection with services registered in service container configuration files
- Plugin systems implement lazy loading patterns with deferred instantiation, verified by presence of LazyContextRepository or similar patterns
- Code organization follows PSR-4 namespace hierarchies with clear separation between core, modules, and test directories
- Handler classes and Hook implementations are organized in dedicated classes rather than scattered across procedural files
- Static analysis tools report no service container configuration errors or circular dependency issues

## Enforcement

- Verified by: Automated static analysis in CI pipeline checking for PSR-4 compliance and service container configuration validity
- Verified by: Code review checklist requiring verification of dependency injection usage and plugin pattern implementation
- Verified by: Architecture review board approval for new modules, verifying adherence to service-oriented patterns
- Verified by: PHPStan or Psalm static analysis at level 6+ to detect type safety issues and improper instantiation patterns
- Violation handling: CI pipeline fails if static analysis detects service container configuration errors or PSR-4 violations
- Violation handling: Code review blocks merge if new code uses direct instantiation instead of dependency injection without documented exception
- Violation handling: Architecture review board provides feedback and required changes for modules not following established patterns
- Violation handling: Technical debt tickets created for legacy code violations with prioritization based on module criticality and change frequency
- Exception process: Developer submits exception request to Architecture Review Board with justification (performance data, legacy constraints, etc.)
- Exception process: Architecture Review Board evaluates request within 5 business days, considering impact, alternatives, and migration path
- Exception process: Approved exceptions documented in ADR with specific scope, timeline, and conditions for removal
- Exception process: Exceptions reviewed quarterly to assess whether conditions still apply and whether migration is feasible