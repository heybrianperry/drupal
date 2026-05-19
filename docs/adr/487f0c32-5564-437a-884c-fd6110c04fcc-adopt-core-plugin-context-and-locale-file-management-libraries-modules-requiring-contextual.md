# Adopt Core Plugin Context and Locale File Management Libraries: Modules Requiring Contextual

Status: proposed
Date: 2024-01-20
Deciders: Detection Pipeline (automated)

## Context

- The codebase demonstrates consistent usage of Drupal Core plugin context management libraries (LazyContextRepository, EntityContext, ContextHandler) across 59 files with 80.35% confidence
- Locale file management components (LocaleFileManager, RemoteFileStatus) are used extensively for translation and internationalization workflows
- Core modules including toolbar, content_moderation, locale, file, and system tests rely on these standardized library patterns
- The pattern shows architectural consistency in how plugins receive contextual information and how locale files are managed across the system
- Evidence from core/lib/Drupal/Core/Plugin/Context/ and core/modules/locale/ indicates these are foundational architectural components

## Problem Statement

Without standardized libraries for plugin context management and locale file handling, the codebase would suffer from inconsistent implementations, duplicated logic, and fragmented approaches to dependency injection, contextual awareness, and internationalization. This would increase maintenance burden and reduce system cohesion.

## Decision

1. SHOULD: Modules requiring contextual plugin behavior SHOULD leverage the core context libraries rather than implementing custom context management

## Policy Block

- SHOULD Modules requiring contextual plugin behavior SHOULD leverage the core context libraries rather than implementing custom context management

In scope:
- All Drupal core modules and contributed modules
- Plugin implementations requiring contextual information
- Translation and internationalization workflows
- Entity moderation and content workflow systems
- Toolbar and UI components requiring context awareness

Out of scope:
- Non-Drupal PHP applications
- Static content without plugin architecture
- Systems not requiring internationalization
- Legacy code scheduled for deprecation

Exceptions:
- EXC-001: Performance-critical paths require direct context access without lazy loading overhead
- EXC-002: Third-party integration requires alternative context management for compatibility

## Rationale

- Pattern detected across 59 files with 80.35% confidence indicates strong architectural consensus and proven stability
- Centralized context management libraries reduce code duplication and provide consistent plugin behavior across the entire system
- Standardized locale file management ensures reliable internationalization workflows and reduces translation-related bugs
- Core library usage in critical modules (content_moderation, toolbar, file) demonstrates production-readiness and architectural importance

## Consequences

Positive:
- Consistent plugin context resolution across all modules reduces integration complexity
- Centralized locale file management simplifies translation workflows and reduces maintenance burden
- Lazy loading of contexts improves performance by deferring expensive operations until needed
- Well-tested core libraries reduce bug surface area compared to custom implementations
- Clear API boundaries make it easier for developers to understand and extend plugin behavior

Negative:
- Developers must learn Drupal-specific context management APIs rather than implementing simpler custom solutions
- Tight coupling to core libraries may complicate testing in isolation without full Drupal bootstrap
- Lazy loading complexity can make debugging context-related issues more challenging
- Migration of legacy code to use standard libraries requires refactoring effort

## Alternatives

- Allow each module to implement custom context management without standardized libraries (rejected)
  Rejected because: Would lead to fragmented implementations, code duplication, inconsistent behavior, and increased maintenance burden across 59+ files
  When valid: Never recommended for core Drupal development; only acceptable for completely isolated custom modules with no plugin integration
- Use dependency injection containers directly without context abstraction layer (rejected)
  Rejected because: Lacks the lazy loading, validation, and plugin-specific features provided by ContextHandler and LazyContextRepository
  When valid: Only for simple services that don't require contextual plugin behavior or runtime context resolution
- Adopt third-party context management library (e.g., Symfony Context) (rejected)
  Rejected because: Drupal's plugin system has specific requirements for entity contexts, lazy loading, and validation that generic libraries don't address
  When valid: Could be considered for future major versions if Symfony provides equivalent functionality

## Risks

- Core library API changes could break dependent modules across the ecosystem
  Mitigation: Maintain strict backward compatibility, use deprecation cycles, provide automated upgrade paths, and follow semantic versioning
  Owner: Drupal Core Maintainers
- Performance overhead from lazy loading and context resolution in high-traffic scenarios
  Mitigation: Implement caching strategies, profile critical paths, provide performance monitoring, and allow exceptions for proven bottlenecks
  Owner: Performance Working Group
- Learning curve for developers unfamiliar with Drupal's context management patterns
  Mitigation: Provide comprehensive documentation, code examples, training materials, and clear error messages for common mistakes
  Owner: Documentation Team and Developer Relations

## Implementation Notes

- Use dependency injection to access LazyContextRepository and ContextHandler services rather than static calls
- When creating custom contexts, extend EntityContext or implement ContextInterface with proper validation
- For locale operations, use LocaleFileManager::getComponent() to access translation files and RemoteFileStatus for remote file tracking
- Leverage locale.translation.inc and locale.bulk.inc for batch translation operations rather than reimplementing file handling
- Review existing implementations in core/modules/content_moderation and core/modules/toolbar for reference patterns

## Continuation Context


Verify commands:
- grep -r "use Drupal\\\\Core\\\\Plugin\\\\Context\\\\" --include="*.php" | wc -l
- grep -r "use Drupal\\\\locale\\\\File\\\\" --include="*.php" | wc -l
- phpstan analyse --level=5 core/lib/Drupal/Core/Plugin/Context/ core/modules/locale/src/File/
- find core/modules -name "*.php" -exec grep -l "LazyContextRepository\|EntityContext\|ContextHandler" {} \; | wc -l

Accept when:
- Grep commands show consistent usage of core context libraries across modules (>50 files)
- Static analysis passes without errors on core context and locale file management classes
- No custom context management implementations found in modules that should use core libraries
- All plugin implementations requiring context use ContextHandler for resolution and validation

## Enforcement

- Verified by: Automated static analysis in CI pipeline checking for proper namespace usage
- Verified by: Code review checklist requiring core library usage for context and locale operations
- Verified by: PHPStan rules enforcing context management patterns
- Verified by: Architectural review for new modules introducing plugin systems
- Violation handling: CI pipeline fails if custom context management is detected in new code without exception approval
- Violation handling: Code review blocks merge requests that bypass core libraries without documented justification
- Violation handling: Automated refactoring suggestions provided for detected violations
- Violation handling: Quarterly architectural audits identify and prioritize legacy code for migration
- Exception process: Submit exception request to architecture review board with performance data or technical justification
- Exception process: Document exception in module README and inline code comments with ticket reference
- Exception process: Exceptions reviewed quarterly to determine if core libraries need enhancement
- Exception process: All exceptions must include migration plan to standard libraries or sunset timeline