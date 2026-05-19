<rule_activation id="feb49042-ebf8-43bf-bacd-9122ece3cdfc" title="Adopt Drupal Service Container for Dependency Injection in Core Modules: Core Module Classes" applies_to="**/*">
These rules are ALWAYS ACTIVE for all Drupal core module development and apply to all classes requiring external dependencies including controllers, event subscribers, forms, services, and plugin implementations.
</rule_activation>

### Rules

- **R-DI-001** MUST_NOT: Core module classes MUST NOT use global functions or static service calls (e.g., `\Drupal::service()`) within business logic when dependencies can be injected.
- **R-DI-002** MUST: All Drupal core module controllers extending ControllerBase implement ContainerInjectionInterface with a static create(ContainerInterface $container) method.
- **R-DI-003** MUST: Event subscribers implementing EventSubscriberInterface use constructor injection for all external dependencies.
- **R-DI-004** MUST: Form classes extending FormBase or ConfigFormBase use constructor injection for all required services.
- **R-DI-005** MUST: Custom services registered in *.services.yml files declare all dependencies in the 'arguments' key with proper service ID prefixes (@) or parameter prefixes (%).
- **R-DI-006** MUST: Plugin implementations requiring external dependencies use constructor injection via the service container.
- **R-DI-007** MUST: Use interface type hints in constructors (e.g., EntityTypeManagerInterface) rather than concrete classes to enable substitution and testing.
- **R-DI-008** SHOULD: Store injected dependencies as private properties with type hints for IDE support.
- **R-DI-009** SHOULD: When refactoring legacy code, start with the most testable components (services, plugins) before tackling controllers and forms.
- **R-DI-010** MAY: Use Drupal Console or Drush generate commands to scaffold new classes with proper DI structure automatically.
- **R-DI-EXC-001** Exception: Static service locator calls (`\Drupal::service()`) are permitted in procedural .module files, hooks, and template preprocess functions where constructor injection is not available.
- **R-DI-EXC-002** Exception: Test classes may instantiate dependencies directly or use mocks without the service container.

### Verify

```bash
# Count ContainerInjectionInterface implementations
grep -r "implements ContainerInjectionInterface" core/modules/*/src --include="*.php" | wc -l

# Count create() method implementations
grep -r "public static function create(ContainerInterface" core/modules/*/src --include="*.php" | wc -l

# Count static service locator calls (excluding tests)
grep -r "\\Drupal::service" core/modules/*/src --include="*.php" --exclude-dir=tests | wc -l

# Count service definition files with arguments
find core/modules -name "*.services.yml" -exec grep -l "arguments:" {} \; | wc -l
```

**Accept when:**
- ContainerInjectionInterface implementation count and create() method count are approximately equal, indicating consistent DI pattern usage
- Static service locator calls (`\Drupal::service`) in src/ directories (excluding tests) are minimal or decreasing over time
- Service definition files (*.services.yml) exist for modules and contain explicit argument declarations
- Code review confirms new controllers, forms, and event subscribers use constructor injection rather than static service access

<enforcement>
Claude Code MUST verify all rules through automated static analysis, code review checklists, and CI pipeline checks. Violations in src/ directories (excluding procedural contexts) MUST trigger build warnings or code review rejection. Exceptions MUST be documented with architectural justification and reviewed quarterly.
</enforcement>