---
name: Page
repository: rhodist-pilot/primitives
source: apps/ssr-testing/app/roving-focus-group/page.tsx
framework: React
written or installed: written
owner: none
score: 48.86
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few hardcoded values
  - few runtime dependencies
  - no known vulnerabilities
  - spacing tokens
  - state coverage
  - style overrides
  - test existence
  - theme compatibility
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Page

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Page
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Page"]{1.0000, 0.2743, 0.5000, 0.0000, 0.0000, 0.8571, 1.0000, 0.5000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 40 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. Update or replace them, critical ones first. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["Page"]
  p1["ButtonGroup"] --> c
  p2["RovingFocusProvider"] --> c
  p3["RovingFocusToggle"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Page
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Page: [0.93, 0.50] radius: 8, color: #1a7f37
    Button: [0.62, 0.48]
    DialogFocusIssue: [0.58, 0.56]
    Home: [0.55, 0.56]
    App · playground-react: [0.50, 0.56]
    App · playground-react: [0.50, 0.56]
    App · playground-react: [0.50, 0.58]
    Example: [0.46, 0.51]
    ToastClose: [0.45, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button](repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-roving-focus-client-button.md) | @repo/ssr-testing | React | 47.7 | Both have a button that can react to focus, show content and be pressed. | Only this one has a heading. Not found in this one: what it is for. |
| [DialogFocusIssue](../rhodist-pilot-headlessui/playground-react-dialogfocusissue.md) | playground-react | React | 52.7 | Both have a button that can react to focus, show content and be pressed, and have a heading. | Only DialogFocusIssue can appear elsewhere on the page and appear only sometimes, and has room for content. Not found in either: what it is for. |
| [Home](../rhodist-pilot-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) | playground-react | React | 52.7 | Both have a button that can react to focus, show content and be pressed, and have a heading. | Only Home can appear elsewhere on the page and appear only sometimes, and has text. Not found in either: what it is for. |
| [App · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) | playground-react | React | 52.7 | Both have a button that can react to focus, show content and be pressed. | Only this one has a heading. Only App · playground-react can appear elsewhere on the page and appear only sometimes, and has room for content. Not found in either: what it is for. |
| [App · playground-react](../rhodist-pilot-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) | playground-react | React | 52.7 | Both have a button that can react to focus, show content and be pressed. | Only this one has a heading. Only App · playground-react can appear elsewhere on the page and appear only sometimes, and has room for content. Not found in either: what it is for. |
| [App · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md) | playground-react | React | 53.5 | Both have a button that can react to focus, show content and be pressed. | Only this one has a heading. Only App · playground-react can appear elsewhere on the page and appear only sometimes, and has room for content. Not found in either: what it is for. |
| [Example](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) | playground-react | React | 49.3 | Both have a button that can react to focus and be pressed, and have a heading. | Only this one has a button that can show content. Only Example can appear elsewhere on the page and appear only sometimes, and has text. Not found in either: what it is for. |
| [ToastClose](../mui-base-ui/base-ui-react-toastclose.md) | @base-ui/react | React | 85.5 | Both have a button that can react to focus, show content and be pressed. | Only this one has a heading. Only ToastClose has a button that can be hidden. Not found in this one: what it is for. |
