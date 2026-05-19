<!-- actual-ai:adr-governance:start -->
# Drupal AI Provider Instructions

## ADR 1: Establish API Documentation Standards for Public/External APIs: Documentation Include Architectural

API documentation MAY include architectural diagrams, sequence diagrams, or additional examples for complex integration scenarios

---

## ADR 2: Establish API Documentation Standards for Public/External APIs: Hook Implementations Document

Hook implementations SHOULD document expected invocation contexts, event triggers, and integration patterns

---

## ADR 3: Establish API Documentation Standards for Public/External APIs: Documentation Include Versioning

API documentation SHOULD include versioning information, deprecation notices, and migration paths for breaking changes

---

## ADR 4: Establish API Documentation Standards for Public/External APIs: Post Update Hooks

Post-update hooks and database migration functions MUST document their purpose, affected entities, and any breaking changes

---

## ADR 5: Establish API Documentation Standards for Public/External APIs: Documentation Include Function

API documentation MUST include function signatures, parameter types and descriptions, return value specifications, and usage examples

---

## ADR 6: Establish API Documentation Standards for Public/External APIs: Public Functions Hooks

All public API functions, hooks, and interfaces MUST be documented in dedicated *.api.php files or inline PHPDoc blocks following Drupal documentation standards

---

## ADR 7: Standardize Extension Testing with Dedicated Test Classes for Discovery and List Operations: Teams Create Additional

Teams MAY create additional specialized test classes for specific extension types (modules, themes, plugins) as needed

---

## ADR 8: Standardize Extension Testing with Dedicated Test Classes for Discovery and List Operations: Extension Tests Executed

Extension tests SHOULD be executed as part of the CI/CD pipeline before deployment to any environment

---

## ADR 9: Standardize Extension Testing with Dedicated Test Classes for Discovery and List Operations: Extension Test Classes

Extension test classes SHOULD be located in the core/tests directory structure following namespace conventions

---

## ADR 10: Standardize Extension Testing with Dedicated Test Classes for Discovery and List Operations: Test Classes Extension

Test classes for extension list operations MUST verify metadata parsing, dependency resolution, and extension enumeration

---

## ADR 11: Standardize Extension Testing with Dedicated Test Classes for Discovery and List Operations: Test Classes Extension

Test classes for extension discovery MUST validate the ability to locate and identify extensions in the filesystem

---

## ADR 12: Standardize Extension Testing with Dedicated Test Classes for Discovery and List Operations: Extension Discovery Functionality

Extension discovery functionality MUST be tested in dedicated test classes separate from extension list management tests

---

## ADR 13: Standardize Observability Logging in Framework Libraries and Modules: Modules Implement Additional

Modules MAY implement additional observability features such as metrics collection or distributed tracing integration where appropriate for performance-critical operations

---

## ADR 14: Standardize Observability Logging in Framework Libraries and Modules: Logging Implementations Not

Logging implementations MUST NOT expose sensitive data such as passwords, tokens, or personally identifiable information in log messages

---

## ADR 15: Standardize Observability Logging in Framework Libraries and Modules: File Operations Event

File operations, event handling, and state changes SHOULD be logged with sufficient detail to reconstruct the sequence of operations during troubleshooting

---

## ADR 16: Standardize Observability Logging in Framework Libraries and Modules: Libraries Modules Log

Libraries and modules SHOULD log at appropriate severity levels (debug, info, warning, error, critical) based on the operational impact of events

---

## ADR 17: Standardize Observability Logging in Framework Libraries and Modules: Logging Implementations Include

Logging implementations MUST include contextual information such as module name, operation type, and relevant identifiers to enable effective filtering and correlation

---

## ADR 18: Standardize Observability Logging in Framework Libraries and Modules: Framework Libraries Modules

All framework libraries and modules MUST implement structured logging using the standard logging interface provided by the framework

---

## ADR 19: Standardize Cache Layer Implementation for Service/API Boundaries: Cache Layers Not

Cache layers MUST NOT cache sensitive data without encryption or appropriate security controls

---

## ADR 20: Standardize Cache Layer Implementation for Service/API Boundaries: Cache Implementations Use

Cache implementations MAY use different storage backends (memory, Redis, etc.) based on scalability requirements

---

## ADR 21: Standardize Cache Layer Implementation for Service/API Boundaries: Cache Layers Provide

Cache layers SHOULD provide metrics or logging for cache hit/miss rates to enable performance monitoring

---

## ADR 22: Standardize Cache Layer Implementation for Service/API Boundaries: Cache Implementations Isolated

Cache implementations SHOULD be isolated from business logic to maintain separation of concerns

---

## ADR 23: Standardize Cache Layer Implementation for Service/API Boundaries: Cache Layers Implement

Cache layers SHOULD implement time-based expiration (TTL) in addition to explicit invalidation

---

## ADR 24: Standardize Cache Layer Implementation for Service/API Boundaries: Cache Keys Deterministic

Cache keys MUST be deterministic and based on request parameters or identifiers to ensure consistent cache hits

---

## ADR 25: Standardize Cache Layer Implementation for Service/API Boundaries: Cache Layer Implementations

Cache layer implementations MUST provide explicit cache invalidation mechanisms to prevent stale data

---

## ADR 26: Standardize Cache Layer Implementation for Service/API Boundaries: Service Boundary Implementations

All service and API boundary implementations that perform repeated data fetching or expensive computations MUST implement a cache layer

---

## ADR 27: Adopt Event-Driven DOM Integration Pattern for Progressive Enhancement: Modules Expose Public

Modules MAY expose public APIs for programmatic interaction with enhanced components

---

## ADR 28: Adopt Event-Driven DOM Integration Pattern for Progressive Enhancement: Javascript Modules Not

JavaScript modules MUST NOT assume specific DOM structure beyond documented integration points

---

## ADR 29: Adopt Event-Driven DOM Integration Pattern for Progressive Enhancement: Dom Queries Scoped

DOM queries SHOULD be scoped to specific contexts or containers to avoid unintended side effects

---

## ADR 30: Adopt Event-Driven DOM Integration Pattern for Progressive Enhancement: Modules Use Feature

Modules SHOULD use feature detection before applying enhancements to verify browser capability

---

## ADR 31: Adopt Event-Driven DOM Integration Pattern for Progressive Enhancement: Javascript Enhancements Not

JavaScript enhancements MUST NOT break baseline HTML functionality when JavaScript fails to load or execute

---

## ADR 32: Adopt Event-Driven DOM Integration Pattern for Progressive Enhancement: Event Handlers Attached

Event handlers MUST be attached using event delegation or after verifying target elements exist in the DOM

---

## ADR 33: Adopt Event-Driven DOM Integration Pattern for Progressive Enhancement: Javascript Modules Wait

JavaScript modules MUST wait for DOM ready state before attempting to query or manipulate DOM elements

---

## ADR 34: Standardize Module API Documentation and Hook Implementation Patterns: Modules Provide Additional

Modules MAY provide additional documentation files for complex API patterns beyond the standard *.api.php file

---

## ADR 35: Standardize Module API Documentation and Hook Implementation Patterns: Preprocessing Classes Placed

Preprocessing classes SHOULD be placed in the src/ directory following PSR-4 autoloading standards

---

## ADR 36: Standardize Module API Documentation and Hook Implementation Patterns: Module Documentation Files

Module API documentation files SHOULD follow a consistent structure with hook definitions, parameter documentation, and return value specifications

---

## ADR 37: Standardize Module API Documentation and Hook Implementation Patterns: Post Update Functions

Post-update functions MUST be placed in dedicated *.post_update.php files following the module_name.post_update.php naming convention

---

## ADR 38: Standardize Module API Documentation and Hook Implementation Patterns: Preprocessing Logic Content

Preprocessing logic for content manipulation MUST be encapsulated in dedicated service classes or hook implementations rather than scattered across multiple files

---

## ADR 39: Standardize Module API Documentation and Hook Implementation Patterns: Modules Providing Hooks

All modules providing hooks or APIs MUST include a dedicated *.api.php file documenting available hooks with parameter descriptions and usage examples

---

## ADR 40: Establish Interface-Based Contracts for Public/External APIs: Internal Use Concrete

Internal APIs MAY use concrete classes directly when no external extensibility is required

---

## ADR 41: Establish Interface-Based Contracts for Public/External APIs: Contracts Include Trait

API contracts SHOULD include trait-based default implementations for common patterns (e.g., ContextAwarePluginAssignmentTrait) to reduce boilerplate

---

## ADR 42: Establish Interface-Based Contracts for Public/External APIs: Public Interfaces Support

Public interfaces SHOULD support decorator and proxy patterns through consistent method signatures and return types

---

## ADR 43: Establish Interface-Based Contracts for Public/External APIs: Interface Contracts Placed

Interface contracts SHOULD be placed in dedicated namespace paths (e.g., /Core/Plugin/Context/) separate from implementations

---

## ADR 44: Establish Interface-Based Contracts for Public/External APIs: External Consumers Not

External consumers MUST NOT depend directly on concrete implementations; all dependencies MUST reference interface contracts

---

## ADR 45: Establish Interface-Based Contracts for Public/External APIs: Public Interfaces Versioned

Public API interfaces MUST be versioned and changes MUST follow semantic versioning principles (breaking changes require major version increment)

---

## ADR 46: Establish Interface-Based Contracts for Public/External APIs: Interface Definitions Include

Interface definitions MUST include comprehensive PHPDoc annotations describing method behavior, parameters, exceptions, and usage examples

---

## ADR 47: Establish Interface-Based Contracts for Public/External APIs: Public External Defined

All public and external APIs MUST be defined as PHP interfaces with explicit method signatures, parameter types, and return types

---

## ADR 48: Adopt Service-Oriented Plugin Architecture for PHP Module Libraries: Test Infrastructure Not

Test infrastructure SHOULD NOT be mixed with production code; test modules and fixtures SHOULD reside in dedicated test directories

---

## ADR 49: Adopt Service-Oriented Plugin Architecture for PHP Module Libraries: Core Library Code

Core library code MUST NOT directly instantiate module-specific classes; all cross-module dependencies MUST be resolved through service containers or plugin managers

---

## ADR 50: Adopt Service-Oriented Plugin Architecture for PHP Module Libraries: Modules Provide Entity

Modules MAY provide entity-specific handlers that extend base handler classes to customize behavior for particular entity types

---

## ADR 51: Adopt Service-Oriented Plugin Architecture for PHP Module Libraries: File Management Operations

File management operations SHOULD be abstracted behind manager classes (e.g., LocaleFileManager) that encapsulate business logic and external dependencies

---

## ADR 52: Adopt Service-Oriented Plugin Architecture for PHP Module Libraries: Hook Implementations Organized

Hook implementations SHOULD be organized in dedicated Hook classes (e.g., DatabaseTestHooks, ToolbarTestHooks) to improve discoverability and maintainability

---

## ADR 53: Adopt Service-Oriented Plugin Architecture for PHP Module Libraries: Module Specific Functionality

Module-specific functionality SHOULD be encapsulated in dedicated handler classes (e.g., ModerationHandler, TaxonomyTermModerationHandler) rather than scattered across procedural code

---

## ADR 54: Adopt Service-Oriented Plugin Architecture for PHP Module Libraries: Context Handlers Provide

Context handlers MUST provide explicit interfaces for context management, allowing plugins to declare and consume contextual data in a type-safe manner

---

## ADR 55: Adopt Service-Oriented Plugin Architecture for PHP Module Libraries: Services Components Registered

Services and components MUST be registered in dependency injection containers rather than instantiated directly, enabling loose coupling and testability

---

## ADR 56: Adopt Service-Oriented Plugin Architecture for PHP Module Libraries: Plugin Systems Implement

Plugin systems MUST implement lazy loading patterns (e.g., LazyContextRepository) to defer instantiation until required, reducing memory footprint and initialization overhead

---

## ADR 57: Adopt Service-Oriented Plugin Architecture for PHP Module Libraries: Module Libraries Organized

All module libraries MUST be organized using namespace hierarchies following PSR-4 autoloading standards with clear separation between core, modules, and test code

---

## ADR 58: Adopt Drupal Service Container for Dependency Injection in Core Modules: Classes Use Lazy

Classes MAY use lazy loading patterns (e.g., LazyContextRepository) for expensive dependencies that are not always needed

---

## ADR 59: Adopt Drupal Service Container for Dependency Injection in Core Modules: Dependencies Stored Private

Dependencies SHOULD be stored as private or protected class properties and accessed through methods rather than exposed publicly

---

## ADR 60: Adopt Drupal Service Container for Dependency Injection in Core Modules: Constructor Parameters Type

Constructor parameters SHOULD be type-hinted with interfaces rather than concrete implementations to maximize flexibility

---

## ADR 61: Adopt Drupal Service Container for Dependency Injection in Core Modules: Service Definitions Declared

Service definitions SHOULD be declared in module.services.yml files with explicit dependency declarations

---

## ADR 62: Adopt Drupal Service Container for Dependency Injection in Core Modules: Core Module Classes

Core module classes MUST NOT use global functions or static service calls (e.g., \Drupal::service()) within business logic when dependencies can be injected

---

## ADR 63: Adopt Drupal Service Container for Dependency Injection in Core Modules: Static Create Methods

Static create() methods MUST be implemented to instantiate objects from the service container, accepting ContainerInterface as the parameter

---

## ADR 64: Adopt Drupal Service Container for Dependency Injection in Core Modules: Classes Dependency Injection

Classes using dependency injection MUST implement the appropriate container-aware interface (ContainerInjectionInterface for controllers/forms, or extend ServiceProviderBase for services)

---

## ADR 65: Adopt Drupal Service Container for Dependency Injection in Core Modules: Drupal Core Module

All Drupal core module classes requiring external dependencies (controllers, event subscribers, forms, services, plugins) MUST use constructor injection to receive dependencies

---

## ADR 66: Adopt Lazy Loading Pattern for Plugin and Context Management: Modules Implement Custom

Modules MAY implement custom lazy loading strategies for domain-specific requirements, provided they maintain the transparency requirement of R-20-004

---

## ADR 67: Adopt Lazy Loading Pattern for Plugin and Context Management: Lazy Loading Not

Lazy loading MUST NOT introduce race conditions or inconsistent state when the same component is accessed concurrently

---

## ADR 68: Adopt Lazy Loading Pattern for Plugin and Context Management: Resource Intensive Module

Resource-intensive module components (file handlers, translation managers, moderation workflows) SHOULD implement lazy initialization to minimize memory footprint

---

## ADR 69: Adopt Lazy Loading Pattern for Plugin and Context Management: Lazy Loading Implementations

Lazy loading implementations MUST maintain transparent access semantics where consumers cannot distinguish between lazy and eager initialization

---

## ADR 70: Adopt Lazy Loading Pattern for Plugin and Context Management: Lazy Loaded Components

Lazy-loaded components SHOULD use DefaultLazyPluginCollection or DefaultSingleLazyPluginCollection base classes to ensure consistent lazy loading behavior

---

## ADR 71: Adopt Lazy Loading Pattern for Plugin and Context Management: Context Repositories Defer

Context repositories MUST defer context object creation until the context is explicitly requested by a consumer

---

## ADR 72: Adopt Lazy Loading Pattern for Plugin and Context Management: Plugin Collections Implement

Plugin collections MUST implement lazy instantiation patterns where plugins are only created when first accessed, not during collection initialization

---

## ADR 73: Adopt Core Plugin Context and Locale File Management Libraries: Custom Modules Extend

Custom modules MAY extend core context classes to provide specialized context types while maintaining API compatibility

---

## ADR 74: Adopt Core Plugin Context and Locale File Management Libraries: Translation Locale Operations

Translation and locale operations SHOULD use the standardized locale.translation.inc and locale.bulk.inc include files

---

## ADR 75: Adopt Core Plugin Context and Locale File Management Libraries: Modules Requiring Contextual

Modules requiring contextual plugin behavior SHOULD leverage the core context libraries rather than implementing custom context management

---

## ADR 76: Adopt Core Plugin Context and Locale File Management Libraries: Remote Translation File

Remote translation file status tracking MUST use Drupal\locale\File\RemoteFileStatus

---

## ADR 77: Adopt Core Plugin Context and Locale File Management Libraries: Locale File Operations

Locale file operations MUST use Drupal\locale\File\LocaleFileManager for translation file management

---

## ADR 78: Adopt Core Plugin Context and Locale File Management Libraries: Context Resolution Validation

Context resolution and validation MUST be handled through Drupal\Core\Plugin\Context\ContextHandler

---

## ADR 79: Adopt Core Plugin Context and Locale File Management Libraries: Entity Based Contexts

Entity-based contexts MUST be created using Drupal\Core\Plugin\Context\EntityContext

---

## ADR 80: Adopt Core Plugin Context and Locale File Management Libraries: Plugin Context Management

Plugin context management MUST use Drupal\Core\Plugin\Context\LazyContextRepository for lazy-loading contextual information

---

## ADR 81: Standardize Plugin Context Management and Service Integration Patterns: Modules Implement Custom

Modules MAY implement custom context repositories for specialized use cases, provided they adhere to the base repository interface contract

---

## ADR 82: Standardize Plugin Context Management and Service Integration Patterns: Test Modules Mirror

Test modules SHOULD mirror production architectural patterns to validate service integration and context handling behaviors

---

## ADR 83: Standardize Plugin Context Management and Service Integration Patterns: Entity Specific Context

Entity-specific context classes MUST extend base context abstractions and MUST provide entity type metadata

---

## ADR 84: Standardize Plugin Context Management and Service Integration Patterns: Hook Implementations Organized

Hook implementations SHOULD be organized into dedicated Hook classes (e.g., DatabaseTestHooks, ToolbarTestHooks) rather than procedural hook functions

---

## ADR 85: Standardize Plugin Context Management and Service Integration Patterns: Context Handlers Implement

Context handlers SHOULD implement validation and type checking for context objects before consumption by plugins

---

## ADR 86: Standardize Plugin Context Management and Service Integration Patterns: Public Contracts Defined

Public API contracts MUST be defined through typed interfaces with documented method signatures and return types

---

## ADR 87: Standardize Plugin Context Management and Service Integration Patterns: Service Classes Declare

Service classes MUST declare dependencies through constructor injection and MUST be registered in service containers with explicit dependency declarations

---

## ADR 88: Standardize Plugin Context Management and Service Integration Patterns: Plugin Context Management

All plugin context management MUST utilize dedicated repository classes (e.g., LazyContextRepository) that implement lazy-loading and caching strategies

---

## ADR 89: Adopt Event-Driven Integration Pattern for UI Component Interactions: Components Not Maintain

Components MUST NOT maintain direct references to other components for the purpose of invoking their methods across integration boundaries

---

## ADR 90: Adopt Event-Driven Integration Pattern for UI Component Interactions: Components Use Event

Components MAY use event bubbling and capturing phases to implement event delegation patterns for performance optimization

---

## ADR 91: Adopt Event-Driven Integration Pattern for UI Component Interactions: Event Detail Objects

Event detail objects SHOULD contain all necessary data for handlers to respond without requiring access to global state or direct component references

---

## ADR 92: Adopt Event-Driven Integration Pattern for UI Component Interactions: Event Names Follow

Event names SHOULD follow a consistent naming convention that clearly identifies the source component and action (e.g., 'dialog:reposition', 'file:upload:complete')

---

## ADR 93: Adopt Event-Driven Integration Pattern for UI Component Interactions: Event Handlers Removed

Event handlers SHOULD be removed using removeEventListener() when components are destroyed or unmounted to prevent memory leaks

---

## ADR 94: Adopt Event-Driven Integration Pattern for UI Component Interactions: Custom Events Dispatched

Custom events MUST be dispatched using CustomEvent or Event constructors with appropriate event detail payloads

---

## ADR 95: Adopt Event-Driven Integration Pattern for UI Component Interactions: Event Listeners Registered

Event listeners MUST be registered using addEventListener() with proper event type specification and handler functions

---

## ADR 96: Adopt Event-Driven Integration Pattern for UI Component Interactions: Components Communicate Across

UI components MUST communicate across integration boundaries using DOM events (native or custom) rather than direct method invocation

---

## ADR 97: Adopt CSS Override Specificity Pattern for Theme Customization: Templates Include Utility

Templates MAY include utility classes alongside semantic classes to provide additional styling flexibility

---

## ADR 98: Adopt CSS Override Specificity Pattern for Theme Customization: Base Styles Not

Base styles SHOULD NOT use ID selectors or deeply nested selectors that create high specificity barriers

---

## ADR 99: Adopt CSS Override Specificity Pattern for Theme Customization: Component Specific Classes

Component-specific classes SHOULD be prefixed with the component or module name to avoid naming collisions

---

## ADR 100: Adopt CSS Override Specificity Pattern for Theme Customization: Templates Provide Multiple

Templates SHOULD provide multiple CSS hook points (classes, data attributes) at different specificity levels for granular customization

---

## ADR 101: Adopt CSS Override Specificity Pattern for Theme Customization: Template Markup Not

Template markup MUST NOT use inline styles that would require !important to override

---

## ADR 102: Adopt CSS Override Specificity Pattern for Theme Customization: Base Component Styles

Base component styles MUST use low-specificity selectors to allow easy overriding by theme-specific styles

---

## ADR 103: Adopt CSS Override Specificity Pattern for Theme Customization: Template Files Use

Template files MUST use semantic CSS class naming that establishes a clear specificity hierarchy for theme overrides

---

## ADR 104: Standardize Test Organization for Core Module Testing: Test Files Include

Test files MAY include additional organizational subdirectories to group related test concerns

---

## ADR 105: Standardize Test Organization for Core Module Testing: Tests Discoverable Phpunit

All tests MUST be discoverable by PHPUnit test discovery mechanisms through proper namespace and directory structure

---

## ADR 106: Standardize Test Organization for Core Module Testing: Test Files Organized

Test files SHOULD be organized in subdirectories that mirror the functional area being tested (e.g., PageCache, Extension)

---

## ADR 107: Standardize Test Organization for Core Module Testing: Functional Tests Requiring

Functional tests requiring JavaScript SHOULD be placed in tests/src/FunctionalJavascript/ directory

---

## ADR 108: Standardize Test Organization for Core Module Testing: Unit Tests Placed

Unit tests MUST be placed in tests/src/Unit/ directory and MUST NOT have external dependencies

---

## ADR 109: Standardize Test Organization for Core Module Testing: Test Class Names

Test class names MUST end with 'Test' suffix and match the filename

---

## ADR 110: Standardize Test Organization for Core Module Testing: Test Files Organized

All test files MUST be organized in a hierarchical directory structure under tests/src/ with subdirectories indicating test type (Unit, Functional, FunctionalJavascript, Kernel)
<!-- actual-ai:adr-governance:end -->
