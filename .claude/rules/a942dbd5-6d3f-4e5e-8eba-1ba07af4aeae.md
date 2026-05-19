<rule_activation id="a942dbd5-6d3f-4e5e-8eba-1ba07af4aeae" title="Adopt CSS Override Specificity Pattern for Theme Customization: Template Files Use" applies_to="**/*.twig,**/*.css">
These rules are ALWAYS ACTIVE for all Twig template files and CSS files in core modules, theme overrides, and design system components. They establish a consistent CSS specificity hierarchy to enable predictable theme customization without !important declarations or specificity conflicts.
</rule_activation>

### Rules

- **R-CSS-001** MUST: Template files MUST use semantic CSS class naming that establishes a clear specificity hierarchy for theme overrides.
- **R-CSS-002** MUST: Template files MUST NOT contain inline styles (style="...") except where EXC-001 or EXC-002 applies.
- **R-CSS-003** MUST: CSS files MUST NOT use ID selectors (#identifier) for component styling, except in drupal-prefixed contexts.
- **R-CSS-004** MUST: CSS selectors in component styles MUST use class-based specificity with minimal nesting (maximum 3 levels).
- **R-CSS-005** SHOULD: Theme override capability SHOULD be verified through test cases demonstrating custom themes can override base styles without !important.

### Verify

```bash
# Check for inline styles in template files (should be 0 or minimal)
grep -r 'style="' core/modules/*/templates/*.twig | wc -l

# Check for ID selectors in CSS files (should be minimal, excluding drupal- prefixed)
grep -r '#[a-zA-Z]' core/modules/*/css/*.css | grep -v 'drupal-' | wc -l

# Run stylelint with specificity configuration
stylelint 'core/modules/**/css/*.css' --config .stylelintrc-specificity.json
```

**Accept when:**
- Template files contain semantic CSS classes without inline styles
- CSS selectors use class-based specificity with minimal nesting (max 3 levels)
- Theme override tests pass, demonstrating that custom themes can override base styles without !important
- Stylelint reports no high-specificity violations in component CSS files
- All Twig template files in core modules follow the specificity guidelines
- No ID selectors appear in component CSS (except drupal-prefixed contexts)

<enforcement>
Claude Code MUST verify CSS specificity compliance before accepting template or stylesheet changes. Violations in CI pipeline checks MUST block merge. Code review MUST include specificity checklist verification. Exceptions require architectural review and EXC-ID documentation.
</enforcement>