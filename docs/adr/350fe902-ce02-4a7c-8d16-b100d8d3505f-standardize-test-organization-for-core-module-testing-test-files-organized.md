# Standardize Test Organization for Core Module Testing: Test Files Organized

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Context

- The codebase contains multiple test files organized in a structured hierarchy under core/modules and core/tests directories, indicating a mature testing infrastructure
- Test files are categorized by type (Unit, FunctionalJavascript) and purpose (PageCache, Extension management), suggesting a need for consistent test organization patterns
- The pattern appears across 4 files with 82.53% confidence, indicating a well-established convention for test structure and organization
- Tests are organized to support continuous integration workflows, with clear separation between unit tests, functional tests, and integration tests
- The facet 'data.access.patterns' suggests these tests validate data access and manipulation patterns within the CI/CD pipeline

## Problem Statement

Without standardized test organization and structure, CI/CD pipelines become difficult to maintain, test execution becomes unpredictable, and developers struggle to locate and create appropriate tests for new features. The lack of consistent test categorization can lead to longer build times, unclear test failures, and reduced confidence in automated testing results.

## Decision

1. MUST: All test files MUST be organized in a hierarchical directory structure under tests/src/ with subdirectories indicating test type (Unit, Functional, FunctionalJavascript, Kernel)

## Policy Block

- MUST All test files MUST be organized in a hierarchical directory structure under tests/src/ with subdirectories indicating test type (Unit, Functional, FunctionalJavascript, Kernel)

In scope:
- All test files in core/modules/*/tests/ directories
- All test files in core/tests/ directories
- Unit tests, Functional tests, FunctionalJavascript tests, and Kernel tests
- Test organization for CI/CD pipeline execution

Out of scope:
- Third-party module tests outside of core
- Custom project-specific test organization
- Performance tests or load tests with different organizational requirements
- Manual testing procedures and documentation

## Rationale

- Consistent test organization enables CI/CD pipelines to efficiently discover and execute tests in parallel, reducing overall build times
- Clear directory structure based on test type allows developers to quickly locate relevant tests and understand testing coverage
- Hierarchical organization mirrors the functional architecture of the codebase, making it intuitive to find tests for specific components
- Standardized naming and structure facilitates automated test generation, reporting, and maintenance tooling

## Consequences

Positive:
- Improved test discoverability and maintainability across the entire codebase
- Faster CI/CD pipeline execution through optimized test categorization and parallel execution
- Reduced cognitive load for developers when writing or locating tests
- Better test coverage visibility through structured organization

Negative:
- Requires migration effort for existing tests that don't follow the standard structure
- May create deeply nested directory structures for complex modules
- Developers must learn and remember the organizational conventions
- Refactoring code may require moving test files to maintain structural alignment

## Alternatives

- Flat test directory structure with all tests in a single directory (rejected)
  Rejected because: Flat structure becomes unmanageable at scale, makes test discovery slow, and provides no semantic information about test type or purpose
  When valid: Only appropriate for very small projects with fewer than 20 test files
- Organize tests by feature rather than by test type (rejected)
  Rejected because: Feature-based organization makes it difficult for CI/CD pipelines to selectively run test types (e.g., fast unit tests vs. slow functional tests)
  When valid: May be appropriate for microservices with isolated feature boundaries
- Co-locate tests with source code in the same directory (rejected)
  Rejected because: Mixing test and production code complicates deployment, increases security risks, and makes it harder to exclude tests from production builds
  When valid: Acceptable for compiled languages where tests are excluded at build time

## Risks

- Inconsistent application of organizational standards across different modules and teams
  Mitigation: Implement automated linting and CI checks to validate test file locations and naming conventions
  Owner: engineering team
- Deep directory nesting may exceed filesystem path length limits on some operating systems
  Mitigation: Monitor path lengths and establish maximum nesting depth guidelines; use shorter directory names where appropriate
  Owner: engineering team
- Test organization changes may break existing CI/CD pipeline configurations
  Mitigation: Version control pipeline configurations and test organizational changes together; provide migration guides and automated migration scripts
  Owner: DevOps team

## Implementation Notes

- Use PHPUnit's test discovery configuration to automatically find tests based on directory structure and naming conventions
- Create template generators or scaffolding tools to help developers create properly structured test files
- Document the organizational structure in developer guidelines with examples for each test type
- Implement pre-commit hooks or CI checks to validate that new test files follow the organizational standards

## Continuation Context


Verify commands:
- find core/modules/*/tests/src -type f -name '*Test.php' | grep -v -E '/(Unit|Functional|FunctionalJavascript|Kernel)/' && echo 'Found misplaced tests' || echo 'Test organization valid'
- phpunit --list-tests --testsuite=unit 2>&1 | grep -q 'No tests executed' && echo 'Unit test discovery failed' || echo 'Unit tests discoverable'
- find core/tests -type f -name '*.php' ! -name '*Test.php' -path '*/tests/src/*' | wc -l | grep -q '^0$' && echo 'All test files properly named' || echo 'Found improperly named test files'

Accept when:
- All test files are located in appropriate tests/src/{TestType}/ directories
- PHPUnit can discover and categorize all tests by type without manual configuration
- No test files exist in the root tests/ directory without proper type subdirectory organization

## Enforcement

- Verified by: Automated CI pipeline checks validating test file locations and naming
- Verified by: PHPUnit test discovery validation in pre-merge CI stages
- Verified by: Code review checklist items for new test files
- Violation handling: CI pipeline fails if tests are not in proper directory structure
- Violation handling: Automated comments on pull requests identifying misplaced test files
- Violation handling: Quarterly audits to identify and remediate organizational violations
- Exception process: Document exception rationale in test file header comments
- Exception process: Obtain approval from technical lead or architect for structural exceptions
- Exception process: Add exception to allowlist configuration with expiration date for review