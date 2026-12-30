---
name: RovingFocusToggle
repository: rhodist-pilot/primitives
source: apps/ssr-testing/app/roving-focus-group/roving-focus.client.tsx
framework: React
written or installed: written
owner: none
score: 42.42
findings:
  - border tokens
  - changelog
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few hardcoded values
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - labels from page
  - no known vulnerabilities
  - null tolerance
  - spacing tokens
  - state coverage
  - style overrides
  - test existence
  - theme compatibility
  - translatable text
  - usage examples
  - usage guidance
very similar components:
  - AlertDialog.Action
  - AlertDialog.Cancel
  - AlertDialogAction
  - AlertDialogCancel
  - Button · @base-ui/react
  - Button · @repo/ssr-testing
  - Button · @repo/ssr-testing
  - Button · playground-react
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# RovingFocusToggle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RovingFocusToggle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["RovingFocusToggle"]{0.8125, 0.1778, 0.5833, 0.0000, 0.0000, 0.8571, 0.9167, 0.5000, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: defaultValue. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 5 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. Update or replace them, critical ones first. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["RovingFocusToggle"] --> u0["Page"]
```

**Components built on RovingFocusToggle**

- [Page](repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-page-page.md)

## Similarity

```mermaid
quadrantChart
    title RovingFocusToggle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RovingFocusToggle: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Action: [0.80, 0.97]
    AlertDialog.Cancel: [0.80, 0.97]
    AlertDialogAction: [0.80, 0.97]
    AlertDialogCancel: [0.80, 0.97]
    Button · base-ui/react: [0.80, 0.97]
    Button · playground-react: [0.80, 0.78]
    Button · repo/ssr-testing: [0.80, 0.83]
    Button · repo/ssr-testing: [0.80, 0.83]
```

The most similar is AlertDialog.Action. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [AlertDialogAction](radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [AlertDialogCancel](radix-ui-react-alert-dialog-alertdialogcancel.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · @base-ui/react](../mui-base-ui/base-ui-react-button.md) | @base-ui/react | React | 88.5 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · playground-react](../rhodist-pilot-headlessui/playground-react-button.md) | playground-react | React | 59.1 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-button.md) | @repo/ssr-testing | React | 62.0 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-button.md) | @repo/ssr-testing | React | 62.0 | Both are buttons. Both have a button that can show content and be pressed. | — |
