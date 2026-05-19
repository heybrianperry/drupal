# Adopt Drupal Service Container for Dependency Injection in Core Modules: Classes Dependency Injection

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ACTIVE for all Drupal core module development and applies to all classes requiring external dependencies including controllers, event subscribers, forms, services, and plugin implementations.

## Context

- Drupal core modules extensively use dependency injection through the service container to manage object dependencies and promote loose coupling
- Pattern detected across 15 files with 80.35% confidence, spanning content moderation, system tests, locale, and core plugin systems
- Files include EventSubscribers (WorkspaceSubscriber, DefaultContentSubscriber), Controllers (TestController, DatabaseTestController, LonelyMonkeyController), Forms (ImportForm, EntityModerationForm), and core infrastructure (LazyContextRepository, EntityTypeInfo)
- The pattern signature d644b120e7f4be6bf002450e7db04f66 indicates consistent use of constructor injection and service container integration across diverse module types
- This architectural approach aligns with modern PHP best practices and enables testability, maintainability, and extensibility of Drupal core

## Problem Statement

Drupal core modules require a consistent, standardized approach to managing dependencies between components. Without dependency injection, classes become tightly coupled to their dependencies, making testing difficult, reducing code reusability, and creating maintenance challenges. The service container pattern addresses these issues by centralizing dependency management and enabling constructor injection throughout the codebase.

## Decision

1. MUST: Classes using dependency injection MUST implement the appropriate container-aware interface (ContainerInjectionInterface for controllers/forms, or extend ServiceProviderBase for services)

## Policy Block

- MUST Classes using dependency injection MUST implement the appropriate container-aware interface (ContainerInjectionInterface for controllers/forms, or extend ServiceProviderBase for services)

In scope:
- All Drupal core module controllers extending ControllerBase
- Event subscribers implementing EventSubscriberInterface
- Form classes extending FormBase or ConfigFormBase
- Custom services registered in *.services.yml files
- Plugin implementations requiring external dependencies
- Entity handlers and route providers
- Access checkers and context providers

Out of scope:
- Simple value objects and data transfer objects without dependencies
- Static utility classes providing pure functions
- Legacy procedural code in .module files (until refactored)
- Third-party contributed modules (recommended but not enforced)
- Test fixtures and mock objects in unit tests

Exceptions:
- EXC-001: Static service locator calls (\Drupal::service()) are permitted in procedural .module files, hooks, and template preprocess functions where constructor injection is not available
- EXC-002: Test classes may instantiate dependencies directly or use mocks without the service container

## Rationale

- Pattern detected with 80.35% confidence across 15 diverse core files demonstrates this is an established architectural standard in Drupal core
- Constructor injection enables unit testing by allowing mock dependencies to be injected, improving code quality and test coverage
- Service container centralization provides a single source of truth for object instantiation, making dependency graphs explicit and manageable
- This approach aligns with Symfony framework conventions (which Drupal is built upon) and modern PHP ecosystem best practices, reducing learning curve for developers

## Consequences

Positive:
- Improved testability: Dependencies can be easily mocked or stubbed in unit tests without requiring complex test setup
- Enhanced maintainability: Explicit constructor dependencies make class requirements clear and changes to dependencies are easier to track
- Better code reusability: Classes are decoupled from specific implementations and can be reused in different contexts
- Clearer architecture: Dependency graphs become explicit through service definitions, making system structure easier to understand

Negative:
- Increased boilerplate: Each class requires create() method implementation and constructor parameter handling
- Steeper learning curve: Developers new to Drupal must understand service container concepts before contributing
- Performance overhead: Service container resolution adds minimal runtime overhead compared to direct instantiation
- Refactoring burden: Legacy code using static calls requires significant effort to convert to dependency injection

## Alternatives

- Use static service locator pattern (\Drupal::service()) throughout codebase without constructor injection (rejected)
  Rejected because: Static service calls create hidden dependencies that are difficult to test, violate dependency inversion principle, and make code tightly coupled to Drupal's global state
  When valid: Only valid in procedural contexts (hooks, .module files) where constructor injection is architecturally unavailable
- Implement manual factory pattern without service container integration (rejected)
  Rejected because: Would require maintaining separate factory classes for each component, duplicating the functionality already provided by Symfony's service container, and losing integration with Drupal's module system
  When valid: May be appropriate for complex object creation requiring multi-step initialization beyond simple dependency injection
- Use setter injection instead of constructor injection for dependencies (rejected)
  Rejected because: Setter injection allows objects to exist in incomplete states, makes required dependencies unclear, and complicates testing by requiring additional setup steps
  When valid: Acceptable for truly optional dependencies that have sensible defaults and are not required for core functionality

## Risks

- Circular dependency creation: Two services depending on each other can cause container compilation failures
  Mitigation: Use lazy loading proxies for circular dependencies, refactor to introduce mediating service, or use event-driven communication instead of direct dependencies
  Owner: Module developers and architectural review team
- Service container performance degradation with excessive service definitions or complex dependency graphs
  Mitigation: Monitor container compilation time, use lazy services for expensive dependencies, implement service tagging for collections, and profile service instantiation in production
  Owner: Performance team and core maintainers
- Inconsistent adoption leading to mixed patterns where some code uses DI and other code uses static calls
  Mitigation: Enforce through code review standards, automated static analysis tools, provide clear documentation and examples, and gradually refactor legacy code
  Owner: Engineering team and code reviewers

## Implementation Notes

- For controllers and forms, implement ContainerInjectionInterface and add a static create(ContainerInterface $container) method that extracts services and passes them to the constructor
- Store injected dependencies as private properties (e.g., private EntityTypeManagerInterface $entityTypeManager) with type hints for IDE support
- In *.services.yml files, declare services with 'arguments' key listing service IDs (prefixed with @) or parameters (prefixed with %) in the order matching constructor parameters
- Use interface type hints in constructors (e.g., EntityTypeManagerInterface) rather than concrete classes to enable substitution and testing
- For event subscribers, implement EventSubscriberInterface and register in services.yml with 'tags: [{ name: event_subscriber }]' to enable automatic registration
- When refactoring legacy code, start with the most testable components (services, plugins) before tackling controllers and forms
- Use Drupal Console or Drush generate commands to scaffold new classes with proper DI structure automatically

## Continuation Context


Verify commands:
- grep -r "implements ContainerInjectionInterface" core/modules/*/src --include="*.php" | wc -l
- grep -r "public static function create(ContainerInterface" core/modules/*/src --include="*.php" | wc -l
- grep -r "\\Drupal::service" core/modules/*/src --include="*.php" --exclude-dir=tests | wc -l
- find core/modules -name "*.services.yml" -exec grep -l "arguments:" {} \; | wc -l

Accept when:
- ContainerInjectionInterface implementation count and create() method count are approximately equal, indicating consistent DI pattern usage
- Static service locator calls (\Drupal::service) in src/ directories (excluding tests) are minimal or decreasing over time
- Service definition files (*.services.yml) exist for modules and contain explicit argument declarations
- Code review confirms new controllers, forms, and event subscribers use constructor injection rather than static service access

## Enforcement

- Verified by: Automated static analysis using PHP_CodeSniffer with Drupal coding standards checking for ContainerInjectionInterface usage
- Verified by: Code review checklist requiring verification of dependency injection in all new classes with dependencies
- Verified by: CI pipeline grep checks counting static service locator usage and failing on increases in non-test code
- Verified by: PHPStan or Psalm rules detecting direct service instantiation or missing create() methods
- Violation handling: CI build warnings for new static service locator calls in src/ directories (excluding procedural contexts)
- Violation handling: Code review rejection for new controllers, forms, or services not using constructor injection
- Violation handling: Technical debt tickets created for legacy code violations discovered during refactoring
- Violation handling: Documentation updates required when exceptions are granted with architectural justification
- Exception process: Developer documents technical justification for exception in code comments and pull request description
- Exception process: Architectural review team evaluates whether procedural context genuinely prevents DI usage
- Exception process: If approved, exception is documented in module README.md with follow-up refactoring issue created
- Exception process: Exceptions are reviewed quarterly to identify refactoring opportunities as architecture evolves