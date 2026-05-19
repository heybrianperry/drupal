<rule_activation id="dd0d11d3-acc0-4b43-9d37-ca1a7d23feef" title="Establish API Documentation Standards for Public/External APIs: Documentation Include Architectural" applies_to="**/*.api.php,**/*.post_update.php">
These rules are ALWAYS ACTIVE for all public and external API development, including module APIs, hooks, and post-update functions. All developers creating or modifying public APIs must follow these documentation standards.
</rule_activation>

### Rules

- **R-API-001** MAY: API documentation MAY include architectural diagrams, sequence diagrams, or additional examples for complex integration scenarios.

### Scope

**In scope:**
- All `*.api.php` files defining module hooks and public interfaces
- Post-update functions in `*.post_update.php` files
- Public API classes, interfaces, and traits exposed to external consumers
- Hook definitions and implementations intended for third-party module integration
- Database schema update functions and migration hooks

**Out of scope:**
- Internal private functions and methods not exposed as public APIs
- Test fixtures and mock implementations
- Temporary or experimental APIs marked as internal-only
- Third-party library documentation (governed by upstream projects)

**Exceptions:**
- EXC-001: Legacy APIs with existing external documentation in official handbooks or guides
- EXC-002: Deprecated APIs scheduled for removal within one release cycle

### Verify

```bash
# Verify presence of API documentation files
grep -r "*.api.php" core/modules/*/

# Check PHPDoc compliance
phpcs --standard=Drupal --sniffs=Drupal.Commenting.FunctionComment core/modules/

# Find undocumented post-update functions
find core/modules -name "*.post_update.php" -exec grep -L "@param\|@return" {} \;
```

**Accept when:**
- All public API functions in `*.api.php` files contain complete PHPDoc blocks with @param, @return, and usage examples
- Post-update functions include documentation describing their purpose, affected entities, and any breaking changes
- Code review checklist includes verification of API documentation completeness and quality
- Automated documentation validation passes in CI pipeline without warnings for public API files

<enforcement>
Claude Code MUST verify API documentation standards compliance. Verification is mandatory before accepting changes to public APIs. CI pipeline MUST fail if public API functions lack required PHPDoc blocks. Code review MUST block merge if API documentation is incomplete or missing.
</enforcement>