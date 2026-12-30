---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/transitions/component-examples/peek-a-boo.tsx
framework: React
written or installed: written
owner: none
score: 51.24
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - no debug output
  - no known vulnerabilities
  - small dependency tree
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Home"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 0.8333, 0.3708, 0.0000, 0.3750, 1.0000}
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

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Debug leftovers.** The component contains 4 debugging statements left over from development. Remove it. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Transition"] --> c["Home"]
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    Home · playground-react: [0.66, 0.56]
    Home · playground-react: [0.66, 0.56]
    AppearExample: [0.55, 0.52]
    AlertDialog.Action: [0.54, 0.97]
    AlertDialog.Cancel: [0.54, 0.97]
    AlertDialogAction: [0.54, 0.87]
    AlertDialogCancel: [0.54, 0.87]
    Button: [0.54, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Home · playground-react](playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md) | playground-react | React | 54.9 | Both have a button that can show content and be pressed, and have a button in text and text. | Not found in either: what it is for. |
| [Home · playground-react](playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) | playground-react | React | 54.9 | Both have a button that can show content and be pressed, and have a button in text and text. | Not found in either: what it is for. |
| [AppearExample](playground-react-appearexample.md) | playground-react | React | 52.7 | Both have a button that can show content and be pressed, and have text. | Only this one has a button in text. Only AppearExample can appear only sometimes, and has a button. Not found in either: what it is for. |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both have a button that can show content and be pressed. | Only this one has a button in text, text and room for content. Only AlertDialog.Action has a button. Not found in this one: what it is for. |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both have a button that can show content and be pressed. | Only this one has a button in text, text and room for content. Only AlertDialog.Cancel has a button. Not found in this one: what it is for. |
| [AlertDialogAction](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have a button that can show content and be pressed. | Only this one has a button in text, text and room for content. Only AlertDialogAction has a button. Not found in this one: what it is for. |
| [AlertDialogCancel](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have a button that can show content and be pressed. | Only this one has a button in text, text and room for content. Only AlertDialogCancel has a button. Not found in this one: what it is for. |
| [Button](../mui-base-ui/base-ui-react-button.md) | @base-ui/react | React | 88.5 | Both have a button that can show content and be pressed. | Only this one has a button in text, text and room for content. Only Button has a button. Not found in this one: what it is for. |
