# Establish Interface-Based Contracts for Public/External APIs: Contracts Include Trait

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ACTIVE for all public and external API development. All new public APIs MUST follow interface-based contract patterns. Existing APIs SHOULD be refactored to comply during major version updates.

## Context

- The codebase contains 15 files demonstrating a consistent pattern of interface-based API contracts with 78.50% confidence, indicating a deliberate architectural approach to public API design
- Core plugin system components (ContextHandlerInterface, ContextDefinitionInterface, ContextAwarePluginInterface) establish formal contracts for extensibility and third-party integration
- Public service interfaces (FileRepositoryInterface) and decorator patterns (TestServiceDecorator) demonstrate separation of contract from implementation, enabling dependency injection and testing
- External-facing APIs require stable, versioned contracts to prevent breaking changes and maintain backward compatibility across system updates
- The pattern appears across core libraries, modules, and test infrastructure, suggesting organization-wide adoption of interface-driven design for public boundaries

## Problem Statement

Without formal interface-based contracts for public and external APIs, the system faces challenges in maintaining backward compatibility, enabling extensibility, and providing clear integration points for third-party developers. Direct implementation dependencies create tight coupling, making it difficult to evolve internal implementations without breaking external consumers. The absence of explicit contracts also complicates testing, mocking, and service decoration patterns essential for a plugin-based architecture.

## Decision

1. SHOULD: API contracts SHOULD include trait-based default implementations for common patterns (e.g., ContextAwarePluginAssignmentTrait) to reduce boilerplate

## Policy Block

- SHOULD API contracts SHOULD include trait-based default implementations for common patterns (e.g., ContextAwarePluginAssignmentTrait) to reduce boilerplate

In scope:
- All PHP interfaces exposed through core libraries (/core/lib/Drupal/Core/)
- Plugin system APIs (ContextHandlerInterface, ContextAwarePluginInterface, ContextDefinitionInterface)
- Service interfaces registered in dependency injection containers
- File repository and storage APIs (FileRepositoryInterface)
- APIs documented in .api.php files (locale.api.php)
- Public methods intended for third-party module consumption

Out of scope:
- Internal implementation classes not exposed to external consumers
- Test-only interfaces and mocks (unless part of test framework API)
- Private helper classes within module boundaries
- Temporary or experimental APIs marked as @internal
- Database schema definitions and migration scripts

Exceptions:
- EXC-001: Legacy APIs with established concrete class dependencies may defer interface extraction until next major version
- EXC-002: Performance-critical internal APIs where interface overhead is measurably significant (>5% performance impact)

## Rationale

- Pattern detected across 15 files with 78.50% confidence indicates this is an established architectural standard rather than isolated implementation choice
- Interface-based contracts enable the plugin architecture evidenced by ContextAwarePluginInterface and related components, which is fundamental to system extensibility
- Separation of interface from implementation (as seen in FileRepositoryInterface and TestServiceDecorator) enables dependency injection, testing, and service decoration patterns critical for maintainability
- Formal contracts reduce integration friction for third-party developers by providing stable, documented API boundaries that can evolve independently from internal implementations

## Consequences

Positive:
- Enhanced backward compatibility through stable interface contracts that can be maintained across implementation changes
- Improved testability via dependency injection and mock implementations of interface contracts
- Clearer API boundaries and documentation for third-party developers integrating with the system
- Enabled decorator and proxy patterns for cross-cutting concerns (logging, caching, security) without modifying core implementations
- Reduced coupling between modules and subsystems through contract-based dependencies

Negative:
- Increased initial development overhead requiring both interface definition and concrete implementation
- Additional maintenance burden when evolving APIs requires updating both interface contracts and implementations
- Potential for interface proliferation leading to namespace complexity if not carefully managed
- Learning curve for developers unfamiliar with interface-driven design patterns
- Minor performance overhead from interface dispatch compared to direct concrete class calls (typically negligible)

## Alternatives

- Use abstract base classes instead of interfaces for public API contracts (rejected)
  Rejected because: Abstract classes prevent multiple inheritance and limit flexibility for implementers who may need to extend other base classes. PHP interfaces provide cleaner contract definition without implementation coupling.
  When valid: May be appropriate for internal APIs where shared implementation logic significantly reduces duplication and single inheritance is acceptable
- Rely on duck typing and documentation without formal interface contracts (rejected)
  Rejected because: PHP's type system and IDE tooling require explicit interfaces for type safety, autocompletion, and refactoring support. Duck typing increases runtime errors and reduces developer productivity.
  When valid: Not recommended for PHP; more suitable for dynamically typed languages like Python or JavaScript
- Define interfaces only for APIs with multiple known implementations (rejected)
  Rejected because: Retroactively adding interfaces breaks existing consumers and requires major version changes. Proactive interface definition enables future extensibility without breaking changes.
  When valid: Acceptable for internal APIs with no external consumers and no planned extensibility requirements

## Risks

- Interface contracts may become overly rigid, making it difficult to evolve APIs in response to changing requirements without breaking backward compatibility
  Mitigation: Use semantic versioning with clear deprecation policies. Provide adapter layers for major version transitions. Design interfaces with extensibility in mind (e.g., optional parameters, builder patterns).
  Owner: API Architecture Team
- Inconsistent interface design patterns across different modules may create confusion and integration challenges for third-party developers
  Mitigation: Establish interface design guidelines and review process. Provide interface templates and examples. Conduct regular architecture reviews of new public APIs.
  Owner: Engineering Team / Code Review Process
- Developers may create unnecessary interfaces for internal APIs, leading to over-engineering and maintenance overhead
  Mitigation: Clearly document scope criteria (public vs internal APIs). Provide decision tree for when interfaces are required vs optional. Include scope review in code review checklist.
  Owner: Development Team Leads

## Implementation Notes

- Place interface definitions in dedicated directories following namespace conventions (e.g., /src/[Module]/[Component]Interface.php)
- Use PHPDoc @api annotation to explicitly mark interfaces as public API contracts subject to semantic versioning
- Implement interface segregation principle: create focused, single-purpose interfaces rather than large monolithic contracts
- Provide trait-based default implementations for common interface patterns to reduce boilerplate (following ContextAwarePluginAssignmentTrait pattern)
- Register interface-to-implementation bindings in dependency injection configuration files (services.yml) for automatic resolution
- Include usage examples in interface PHPDoc comments demonstrating typical implementation and consumption patterns

## Continuation Context


Verify commands:
- grep -r "interface.*Interface" core/lib/Drupal/Core/Plugin/Context/ --include="*.php" | wc -l
- find core/modules -name "*Interface.php" -type f | xargs grep -L "@api" | wc -l
- phpstan analyze --level=5 core/lib core/modules --error-format=table | grep -i "interface"
- grep -r "new [A-Z].*Repository(" core/modules --include="*.php" | grep -v "Interface" | wc -l

Accept when:
- All public API classes in core/lib/Drupal/Core/ have corresponding interface definitions with @api annotations
- PHPStan analysis shows zero violations of interface type hints in public API method signatures
- Code review checklist confirms new public APIs include interface contracts before merge approval
- Dependency injection container configuration references interfaces rather than concrete implementations for public services
- API documentation includes interface contracts with comprehensive PHPDoc for all public methods

## Enforcement

- Verified by: Automated PHPStan static analysis in CI pipeline checking interface usage and type compliance
- Verified by: Code review process with explicit checklist item for interface-based public API design
- Verified by: Architecture review board approval required for new public APIs without interface contracts
- Verified by: Automated grep-based checks in CI verifying @api annotations on interface definitions
- Violation handling: CI pipeline fails if PHPStan detects public API methods without interface contracts
- Violation handling: Pull requests adding public APIs without interfaces are blocked from merge until compliance achieved
- Violation handling: Quarterly architecture audits identify non-compliant APIs and create remediation tickets
- Violation handling: Major version releases require interface compliance for all public APIs (no exceptions)
- Exception process: Submit exception request to architecture review board with technical justification (performance data, legacy constraints, migration plan)
- Exception process: Document approved exceptions in EXCEPTIONS.md with target compliance date and responsible team
- Exception process: Exceptions automatically expire at next major version unless explicitly renewed
- Exception process: Monthly review of active exceptions to track progress toward compliance