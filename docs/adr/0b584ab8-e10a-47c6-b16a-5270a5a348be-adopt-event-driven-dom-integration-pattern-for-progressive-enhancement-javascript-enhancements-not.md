# Adopt Event-Driven DOM Integration Pattern for Progressive Enhancement: Javascript Enhancements Not

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ALWAYS ACTIVE for all frontend JavaScript modules that enhance server-rendered HTML with client-side interactivity.

## Context

- Frontend JavaScript modules need to integrate with server-rendered HTML in a way that gracefully degrades when JavaScript is unavailable or fails to load
- DOM manipulation and event binding must occur after the DOM is ready to avoid race conditions and null reference errors
- Multiple independent JavaScript modules may need to enhance the same page without conflicting with each other
- Progressive enhancement requires a clear separation between baseline HTML functionality and JavaScript-enhanced behavior
- The pattern was detected in core UI components (file.js, details.js) that provide enhanced interactivity for standard HTML elements

## Problem Statement

JavaScript modules that enhance server-rendered HTML need a consistent integration pattern that ensures proper timing of DOM manipulation, avoids conflicts between modules, supports progressive enhancement principles, and provides reliable event binding without causing runtime errors when elements are not present.

## Decision

1. MUST: JavaScript enhancements MUST NOT break baseline HTML functionality when JavaScript fails to load or execute

## Policy Block

- MUST JavaScript enhancements MUST NOT break baseline HTML functionality when JavaScript fails to load or execute

In scope:
- All frontend JavaScript modules that enhance server-rendered HTML
- Event binding and DOM manipulation code in client-side scripts
- Progressive enhancement layers for interactive UI components
- Third-party JavaScript integrations that modify page DOM

Out of scope:
- Single-page applications (SPAs) that control the entire DOM lifecycle
- Server-side rendering logic and template generation
- CSS-only enhancements that do not require JavaScript
- Web components with shadow DOM encapsulation

Exceptions:
- EX-001: Critical above-the-fold functionality requires synchronous execution before DOM ready
- EX-002: Legacy browser compatibility requires alternative integration approach

## Rationale

- Pattern detected with 92.50% confidence across 2 core UI component files (file.js, details.js), indicating established architectural practice
- Event-driven DOM integration ensures reliable timing and prevents race conditions that cause null reference errors and failed enhancements
- Progressive enhancement approach aligns with web standards best practices and improves accessibility and resilience
- Consistent integration pattern reduces cognitive load for developers and makes codebase more maintainable

## Consequences

Positive:
- Improved reliability of JavaScript enhancements through proper DOM ready handling
- Better progressive enhancement support ensures baseline functionality works without JavaScript
- Reduced runtime errors from premature DOM manipulation or missing elements
- Consistent pattern across modules improves code maintainability and developer onboarding

Negative:
- Additional boilerplate code required for DOM ready checks and event delegation
- Slight performance overhead from event delegation compared to direct event binding
- Developers must understand progressive enhancement principles to implement correctly
- Testing complexity increases to verify both enhanced and baseline functionality

## Alternatives

- Inline script execution without DOM ready checks (rejected)
  Rejected because: Causes race conditions and null reference errors when scripts execute before DOM elements are available
  When valid: Only valid for scripts placed at end of body tag with no external dependencies
- Framework-based component lifecycle (React, Vue, Angular) (rejected)
  Rejected because: Requires complete rewrite of server-rendered pages and adds significant JavaScript bundle size
  When valid: Valid for new single-page applications or complete application rewrites
- Web Components with custom elements (deferred)
  Rejected because: Browser support and polyfill requirements not yet meeting compatibility targets
  When valid: Consider when browser support reaches 95% of target audience without polyfills

## Risks

- Developers may bypass DOM ready checks for perceived performance gains, introducing race conditions
  Mitigation: Implement linting rules to detect direct DOM manipulation in module scope and require code review for exceptions
  Owner: Frontend Architecture Team
- Event delegation may cause performance issues with high-frequency events (scroll, mousemove) on large DOMs
  Mitigation: Document performance considerations and provide guidance on throttling/debouncing for high-frequency events
  Owner: Performance Engineering Team
- Inconsistent implementation across teams may lead to integration conflicts and duplicate event handlers
  Mitigation: Provide reference implementations and integration testing suite to verify module compatibility
  Owner: Engineering Team

## Implementation Notes

- Use standard DOM ready patterns: DOMContentLoaded event listener or document.readyState check with immediate execution if already loaded
- Implement event delegation using document or container-level listeners with event.target checks for dynamic content
- Wrap enhancement code in feature detection checks (e.g., if (element && element.addEventListener)) to fail gracefully
- Document integration points and expected DOM structure in module header comments for maintainability
- Consider using data attributes (data-*) to mark enhancement targets and store configuration rather than relying on class names or IDs

## Continuation Context


Verify commands:
- grep -r "addEventListener.*DOMContentLoaded" --include="*.js" .
- grep -r "document\.readyState" --include="*.js" .
- eslint --rule 'no-restricted-syntax: [error, {selector: "CallExpression[callee.property.name=\"querySelector\"] > MemberExpression[object.name=\"document\"]", message: "Direct DOM queries should be wrapped in DOM ready check"}]' .

Accept when:
- All JavaScript modules that manipulate DOM include DOM ready checks before element queries
- Event handlers are attached using delegation or after verifying element existence
- Manual testing confirms baseline HTML functionality works with JavaScript disabled
- No console errors related to null reference or undefined element access in production logs

## Enforcement

- Verified by: ESLint rules checking for DOM manipulation patterns outside DOM ready handlers
- Verified by: Code review checklist requiring verification of progressive enhancement support
- Verified by: Automated browser tests running with JavaScript disabled to verify baseline functionality
- Verified by: Integration test suite verifying module compatibility and event handler registration
- Violation handling: ESLint violations block CI pipeline and prevent merge
- Violation handling: Code review identifies missing DOM ready checks and requires revision before approval
- Violation handling: Failed progressive enhancement tests block deployment to production
- Violation handling: Runtime errors from premature DOM access trigger alerts and require hotfix
- Exception process: Developer submits exception request with technical justification and performance data
- Exception process: Frontend Architecture Team reviews request and assesses impact on reliability and maintainability
- Exception process: Approved exceptions require documentation in code comments and architecture decision log
- Exception process: Exceptions are reviewed quarterly and may be revoked if better solutions become available