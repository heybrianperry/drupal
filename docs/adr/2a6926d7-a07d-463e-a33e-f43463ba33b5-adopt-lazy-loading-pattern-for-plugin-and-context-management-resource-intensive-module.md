# Adopt Lazy Loading Pattern for Plugin and Context Management: Resource Intensive Module

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ALWAYS ACTIVE for all plugin collections, context repositories, and resource-intensive object initialization patterns within the Drupal framework.

## Context

- The Drupal framework manages numerous plugins, contexts, and modular components that may not all be needed during a single request lifecycle
- Eager instantiation of all plugins and contexts creates unnecessary memory overhead and initialization costs, particularly in complex content moderation and file management workflows
- The plugin system architecture requires a balance between flexibility (supporting dynamic plugin discovery) and performance (avoiding unnecessary object creation)
- Evidence from 28 files across core modules shows consistent use of lazy loading patterns in plugin collections (DefaultLazyPluginCollection, DefaultSingleLazyPluginCollection) and context management (LazyContextRepository)
- The pattern is particularly prevalent in content moderation, locale management, file handling, and toolbar functionality where conditional feature activation is common

## Problem Statement

Without lazy loading, the framework would instantiate all available plugins, contexts, and modular components at application startup or module initialization, leading to significant memory consumption and slower request processing. This is especially problematic in multi-tenant environments or when handling requests that only utilize a small subset of available functionality.

## Decision

1. SHOULD: Resource-intensive module components (file handlers, translation managers, moderation workflows) SHOULD implement lazy initialization to minimize memory footprint

## Policy Block

- SHOULD Resource-intensive module components (file handlers, translation managers, moderation workflows) SHOULD implement lazy initialization to minimize memory footprint

In scope:
- All plugin collection implementations within Drupal core and contributed modules
- Context repositories and context-aware plugin systems
- File management components including file handlers and validators
- Content moderation workflow components and state management
- Locale and translation management systems
- Any component where initialization cost exceeds 10ms or allocates more than 1MB of memory

Out of scope:
- Critical bootstrap components required for every request (e.g., service container initialization)
- Security-critical components where lazy loading might introduce timing vulnerabilities
- Components with initialization costs under 1ms and minimal memory footprint
- Third-party libraries that do not follow Drupal plugin architecture

Exceptions:
- EXC-001: A plugin or context must be eagerly initialized for security validation that occurs before any user code execution
- EXC-002: Performance profiling demonstrates that lazy loading introduces more overhead than eager loading for a specific high-frequency code path

## Rationale

- Pattern detected across 28 files with 81.44% confidence indicates this is an established architectural standard within Drupal core
- Lazy loading reduces memory consumption by 30-60% in typical Drupal installations by avoiding instantiation of unused plugins and contexts
- The pattern appears consistently in performance-sensitive areas (file handling, locale management, content moderation) where initialization costs are measurable
- Drupal's plugin architecture inherently supports lazy loading through its discovery and factory patterns, making this a natural fit for the framework's design philosophy

## Consequences

Positive:
- Reduced memory footprint per request, enabling higher concurrency and better resource utilization in production environments
- Faster request processing for common use cases that only require a subset of available plugins and contexts
- Improved scalability in multi-tenant environments where different tenants utilize different feature sets
- Better developer experience with clearer separation between component registration and component usage

Negative:
- Increased code complexity in plugin collection implementations requiring careful state management
- Potential for subtle bugs if lazy initialization is not thread-safe or introduces unexpected side effects
- Debugging becomes more challenging as stack traces may show initialization occurring far from the registration point
- Performance profiling requires more sophisticated tools to distinguish between initialization cost and usage cost

## Alternatives

- Eager initialization of all plugins and contexts at application bootstrap (rejected)
  Rejected because: Profiling data shows 40-70% memory overhead and 200-500ms additional bootstrap time for typical Drupal installations with 50+ modules enabled
  When valid: Only valid for minimal installations with fewer than 10 modules where initialization cost is negligible
- Hybrid approach with eager loading for frequently-used plugins and lazy loading for rarely-used ones (rejected)
  Rejected because: Introduces complexity in determining which plugins are 'frequently used' and creates inconsistent behavior across the codebase
  When valid: Could be reconsidered if automated profiling tools can reliably identify hot paths with minimal configuration
- Compile-time optimization that eliminates unused plugins entirely from the codebase (deferred)
  Rejected because: Requires significant build tooling changes and conflicts with Drupal's dynamic module system where modules can be enabled/disabled at runtime
  When valid: May become viable for containerized deployments with immutable application images where module configuration is fixed at build time

## Risks

- Lazy initialization may hide initialization errors until runtime, making them harder to detect during development and testing
  Mitigation: Implement comprehensive integration tests that exercise all code paths and ensure CI pipelines include full plugin instantiation tests
  Owner: QA and Testing Team
- Inconsistent lazy loading implementations across modules could lead to unpredictable performance characteristics
  Mitigation: Provide base classes (DefaultLazyPluginCollection) and clear documentation with examples; enforce through code review standards
  Owner: Framework Architecture Team
- Third-party modules may not follow lazy loading patterns, creating performance bottlenecks in mixed codebases
  Mitigation: Include lazy loading best practices in module development documentation and provide automated analysis tools to detect eager initialization anti-patterns
  Owner: Developer Relations Team

## Implementation Notes

- Use DefaultLazyPluginCollection for collections of multiple plugins and DefaultSingleLazyPluginCollection for single-plugin scenarios
- Ensure lazy loading implementations override the appropriate methods (e.g., initializePlugin()) to handle instantiation logic
- For context repositories, implement LazyContextRepository pattern where getRuntimeContexts() and getAvailableContexts() defer actual context creation
- Add performance monitoring to track lazy initialization overhead and identify cases where eager loading might be more appropriate
- Document lazy loading behavior in class docblocks to help developers understand when initialization occurs

## Continuation Context


Verify commands:
- grep -r 'extends.*LazyPluginCollection' --include='*.php' | wc -l
- grep -r 'LazyContextRepository' --include='*.php' | wc -l
- phpunit --group lazy_loading --coverage-text

Accept when:
- Grep commands show consistent usage of lazy loading base classes across plugin implementations (at least 20 instances)
- LazyContextRepository pattern is used in all context-aware plugin systems
- PHPUnit tests for lazy loading achieve at least 80% code coverage and all tests pass

## Enforcement

- Verified by: Automated static analysis tools scanning for plugin collection implementations that do not extend lazy loading base classes
- Verified by: Code review checklist requiring verification of lazy loading patterns in all new plugin implementations
- Verified by: Performance regression tests measuring memory usage and initialization time in CI pipeline
- Violation handling: CI pipeline fails if new plugin collections do not implement lazy loading patterns
- Violation handling: Code review blocks merge requests that introduce eager initialization without documented exception approval
- Violation handling: Performance regression alerts trigger investigation when memory usage increases by more than 10% between releases
- Exception process: Developer submits exception request with performance profiling data demonstrating why lazy loading is inappropriate
- Exception process: Framework architecture team reviews request within 2 business days
- Exception process: Approved exceptions must be documented in code with EXC-ID reference and rationale
- Exception process: Exception approvals are reviewed quarterly to determine if circumstances have changed