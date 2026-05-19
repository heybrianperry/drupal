<rule_activation id="a91c6cd3-c40b-4bfb-a963-efbfb1ca9af9" title="Standardize Plugin Context Management and Service Integration Patterns: Plugin Context Management" applies_to="**/*">
These rules are ALWAYS ACTIVE for all files matching plugin context management, service integration, and public API contract patterns across core and contributed modules.
</rule_activation>

### Rules

- **R-PCM-001** MUST: All plugin context management MUST utilize dedicated repository classes (e.g., LazyContextRepository) that implement lazy-loading and caching strategies.

### Verify

```bash
# Verify context repository classes with lazy-loading implementation
grep -r 'class.*Repository' core/lib/Drupal/Core/Plugin/Context/ | grep -c 'LazyContextRepository\|EntityContext'

# Verify service definitions exist across modules
find core/modules -name '*.services.yml' -exec grep -l 'class:' {} \; | wc -l

# Verify Hook classes are organized in dedicated namespaces
grep -r 'class.*Hooks' core/modules/*/src/Hook/ | wc -l

# Verify PHP syntax validity in plugin context directories
php -l core/lib/Drupal/Core/Plugin/Context/*.php && echo 'Syntax valid'
```

**Accept when:**
- Context repository classes are present in core plugin system with lazy-loading implementation
- Service definitions exist across modules with explicit dependency declarations
- Hook classes are organized in dedicated Hook namespaces with object-oriented implementations
- All PHP files in plugin context directories pass syntax validation

<enforcement>
Claude Code MUST NOT skip or defer verification. Automated code review tools, static analysis (PHPStan, Psalm), and CI pipeline tests MUST validate service container registration patterns, type declarations, interface compliance, and context repository functionality. Violations block merge and require refactoring or documented exceptions with architecture review board approval.
</enforcement>