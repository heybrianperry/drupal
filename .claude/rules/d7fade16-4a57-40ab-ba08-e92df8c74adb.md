<rule_activation id="d7fade16-4a57-40ab-ba08-e92df8c74adb" title="Adopt Lazy Loading Pattern for Plugin and Context Management: Context Repositories Defer" applies_to="**/*">
These rules are ALWAYS ACTIVE for all plugin collections, context repositories, and resource-intensive object initialization patterns within the Drupal framework.
</rule_activation>

### Rules

- **R-LAZY-001** MUST: Context repositories MUST defer context object creation until the context is explicitly requested by a consumer.

### Scope

**In scope:**
- All plugin collection implementations within Drupal core and contributed modules
- Context repositories and context-aware plugin systems
- File management components including file handlers and validators
- Content moderation workflow components and state management
- Locale and translation management systems
- Any component where initialization cost exceeds 10ms or allocates more than 1MB of memory

**Out of scope:**
- Critical bootstrap components required for every request (e.g., service container initialization)
- Security-critical components where lazy loading might introduce timing vulnerabilities
- Components with initialization costs under 1ms and minimal memory footprint
- Third-party libraries that do not follow Drupal plugin architecture

**Exceptions:**
- EXC-001: A plugin or context must be eagerly initialized for security validation that occurs before any user code execution
- EXC-002: Performance profiling demonstrates that lazy loading introduces more overhead than eager loading for a specific high-frequency code path

### Verify

```bash
# Verify lazy loading base class usage
grep -r 'extends.*LazyPluginCollection' --include='*.php' | wc -l

# Verify LazyContextRepository pattern adoption
grep -r 'LazyContextRepository' --include='*.php' | wc -l

# Run lazy loading test suite with coverage
phpunit --group lazy_loading --coverage-text
```

**Accept when:**
- Grep commands show consistent usage of lazy loading base classes across plugin implementations (at least 20 instances)
- LazyContextRepository pattern is used in all context-aware plugin systems
- PHPUnit tests for lazy loading achieve at least 80% code coverage and all tests pass

### Implementation Guidance

- Use `DefaultLazyPluginCollection` for collections of multiple plugins and `DefaultSingleLazyPluginCollection` for single-plugin scenarios
- Ensure lazy loading implementations override the appropriate methods (e.g., `initializePlugin()`) to handle instantiation logic
- For context repositories, implement `LazyContextRepository` pattern where `getRuntimeContexts()` and `getAvailableContexts()` defer actual context creation
- Add performance monitoring to track lazy initialization overhead and identify cases where eager loading might be more appropriate
- Document lazy loading behavior in class docblocks to help developers understand when initialization occurs

<enforcement>
Claude Code MUST NOT skip or defer verification. All plugin collections and context repositories MUST implement lazy loading patterns as specified. Violations must be flagged during code review and CI pipeline checks must fail for non-compliant implementations without approved exceptions.
</enforcement>