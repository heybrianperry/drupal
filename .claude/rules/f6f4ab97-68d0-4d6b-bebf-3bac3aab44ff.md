<rule_activation id="f6f4ab97-68d0-4d6b-bebf-3bac3aab44ff" title="Standardize Test Organization for Core Module Testing: Test Files Include" applies_to="**/*">
These rules are ALWAYS ACTIVE for all files matching test organization patterns in core/modules and core/tests directories.
</rule_activation>

### Rules

- **R-TEST-001** MAY: Test files MAY include additional organizational subdirectories to group related test concerns

### Verify

```bash
# Verify test files are in appropriate type subdirectories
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

<enforcement>
Claude Code MUST NOT skip or defer verification. Test organization compliance is mandatory for all modifications to test files in core/modules/*/tests/ and core/tests/ directories.
</enforcement>