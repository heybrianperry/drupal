# Standardize Extension Testing with Dedicated Test Classes for Discovery and List Operations: Extension Discovery Functionality

Status: proposed
Date: 2024-01-20
Deciders: Detection Pipeline (automated)

## Context

- Extension systems require robust testing to ensure reliable discovery and management of modular components across the application lifecycle
- The codebase demonstrates a pattern of separating extension discovery logic from extension list management logic through dedicated test classes
- Test coverage for extension mechanisms is critical in CI/CD pipelines to prevent runtime failures when modules, themes, or plugins are added or modified
- The pattern was detected in core test files (ExtensionListTest.php and ExtensionDiscoveryTest.php) indicating this is an established architectural practice

## Problem Statement

Without standardized test classes for extension discovery and list operations, teams may create inconsistent test coverage, leading to gaps in validation of extension loading, dependency resolution, and metadata parsing. This increases the risk of deployment failures and runtime errors in production environments.

## Decision

1. MUST: Extension discovery functionality MUST be tested in dedicated test classes separate from extension list management tests

## Policy Block

- MUST Extension discovery functionality MUST be tested in dedicated test classes separate from extension list management tests

In scope:
- All extension discovery mechanisms (modules, themes, profiles, plugins)
- Extension list management and enumeration functionality
- Extension metadata parsing and validation
- Core extension system test coverage
- CI/CD pipeline test execution

Out of scope:
- Runtime extension loading behavior (covered by integration tests)
- Extension-specific business logic tests
- Performance testing of extension operations
- Manual testing procedures

Exceptions:
- EXC-001: Legacy extension systems that predate this pattern may maintain existing test structures

## Rationale

- The pattern was detected with 80.70% confidence across 2 core test files, indicating this is an established architectural practice in the codebase
- Separating discovery tests from list management tests provides clear separation of concerns and makes test failures easier to diagnose
- Dedicated test classes enable comprehensive coverage of extension system functionality, which is critical for preventing deployment failures
- This pattern aligns with CI/CD best practices by ensuring extension mechanisms are validated before code reaches production

## Consequences

Positive:
- Improved test organization and maintainability through clear separation of extension discovery and list management concerns
- Faster diagnosis of extension-related failures by isolating test failures to specific functional areas
- Reduced risk of deployment failures caused by extension loading or discovery issues
- Better documentation of extension system behavior through comprehensive test coverage

Negative:
- Increased number of test files to maintain (separate classes for discovery and list operations)
- Potential duplication of test setup code across multiple extension test classes
- Learning curve for developers unfamiliar with the distinction between discovery and list management
- Additional CI/CD execution time if extension tests are not optimized

## Alternatives

- Combine all extension testing into a single monolithic test class (rejected)
  Rejected because: Single test classes become difficult to maintain and make it harder to isolate failures to specific functional areas
  When valid: Only appropriate for very simple extension systems with minimal functionality
- Use integration tests exclusively without unit-level extension tests (rejected)
  Rejected because: Integration tests are slower and provide less granular feedback on extension system failures
  When valid: May be acceptable for small projects with limited extension functionality
- Organize tests by extension type (modules, themes) rather than by operation (discovery, list) (deferred)
  Rejected because: null
  When valid: Could be combined with the current approach for projects with highly specialized extension types

## Risks

- Test coverage gaps if teams misunderstand the boundary between discovery and list management tests
  Mitigation: Provide clear documentation and examples showing which functionality belongs in each test class type
  Owner: Engineering team leads
- CI/CD pipeline slowdown if extension tests are not optimized or run inefficiently
  Mitigation: Monitor test execution times and optimize slow tests; consider parallel test execution
  Owner: DevOps team
- Inconsistent adoption across teams leading to fragmented test patterns
  Mitigation: Enforce pattern through code review guidelines and automated linting rules
  Owner: Architecture review board

## Implementation Notes

- Create ExtensionDiscoveryTest classes to validate filesystem scanning, extension detection, and path resolution
- Create ExtensionListTest classes to validate metadata parsing, dependency resolution, and extension enumeration
- Follow existing namespace conventions: place tests in core/tests/Drupal/Tests/Core/Extension/ or equivalent
- Ensure extension tests are included in CI/CD pipeline configuration and run before deployment gates

## Continuation Context


Verify commands:
- find core/tests -name '*ExtensionDiscoveryTest.php' -o -name '*ExtensionListTest.php' | wc -l
- grep -r 'class.*ExtensionDiscoveryTest\|class.*ExtensionListTest' core/tests/ --include='*.php'
- phpunit --group extension --list-tests | grep -E 'Discovery|List'

Accept when:
- At least one ExtensionDiscoveryTest class exists testing filesystem discovery functionality
- At least one ExtensionListTest class exists testing metadata and enumeration functionality
- Extension tests are executed in the CI/CD pipeline and must pass before deployment

## Enforcement

- Verified by: Automated CI/CD pipeline execution of extension test suites
- Verified by: Code review checklist requiring extension test coverage for extension system changes
- Verified by: Static analysis tools checking for presence of required test classes
- Violation handling: CI/CD pipeline fails if extension tests do not exist or do not pass
- Violation handling: Pull requests modifying extension system code are blocked without corresponding test updates
- Violation handling: Quarterly architecture reviews identify and remediate test coverage gaps
- Exception process: Request exception through architecture review board with documented justification
- Exception process: Provide alternative testing strategy demonstrating equivalent coverage
- Exception process: Document exception in ADR exceptions log with expiration date and migration plan