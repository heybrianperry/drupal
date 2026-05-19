<rule_activation id="3be65a11-323b-4abc-8caa-6ca2ac0bf30f" title="Standardize Test Organization for Core Module Testing: Test Class Names" applies_to="core/modules/*/tests/**/*.php core/tests/**/*.php">
These rules are ALWAYS ACTIVE for all test files in core/modules and core/tests directories.
</rule_activation>

### Rules

- **R-TEST-001** MUST: Test class names MUST end with 'Test' suffix and match the filename

### Verify

```bash
# Verify test files are in proper directory structure
find core/modules/*/tests/src -type f -name '*Test.php' | grep -v -E '/(Unit|Functional|FunctionalJavascript|Kernel)/' && echo 'Found misplaced tests' || echo 'Test organization valid'

# Verify PHPUnit can discover unit tests
phpunit --list-tests --testsuite=unit 2>&1 | grep -q 'No tests executed' && echo 'Unit test discovery failed' || echo 'Unit tests discoverable'

# Verify all test files are properly named
find core/tests -type f -name '*.php' ! -name '*Test.php' -path '*/tests/src/*' | wc -l | grep -q '^0$' && echo 'All test files properly named' || echo 'Found improperly named test files'
```

**Accept when:**
- All test files are located in appropriate tests/src/{TestType}/ directories
- PHPUnit can discover and categorize all tests by type without manual configuration
- No test files exist in the root tests/ directory without proper type subdirectory organization
- All test class names end with 'Test' suffix and match their filename

<enforcement>
Claude Code MUST NOT skip or defer verification. All test files in scope MUST comply with R-TEST-001 before code is committed.
</enforcement>