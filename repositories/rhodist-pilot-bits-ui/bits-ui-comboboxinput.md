---
name: ComboboxInput
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/combobox/components/combobox-input.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 69.92
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - ColorPreview
  - DateTimePicker
  - Input
  - ShakeErrorExample
  - TextFieldMandatoryWithHelper
  - TextFieldUIView
  - TextFieldWithCounter
  - TextFieldWithState
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ComboboxInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ComboboxInput"]{1.0000, 1.0000, 0.7000, 0.1857, 0.0000, 0.7857, 0.9167, 1.0000, 0.4000, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: id, ref, child. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 158.2 KB of code from outside its repository, mostly from runed, @floating-ui/core, @floating-ui/dom. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 47.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["FloatingLayer.Anchor"] --> c["ComboboxInput"]
  c --> u0["SsrIdsTest"]
```

**Components built on ComboboxInput**

- [SsrIdsTest](bits-ui-ssridstest.md)

## Similarity

```mermaid
quadrantChart
    title ComboboxInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxInput: [0.93, 0.50] radius: 8, color: #1a7f37
    DateTimePicker: [0.85, 0.52]
    Input: [0.78, 0.30]
    TextFieldMandatoryWithHelper: [0.78, 0.26]
    TextFieldUIView: [0.78, 0.58]
    TextFieldWithCounter: [0.78, 0.26]
    TextFieldWithState: [0.78, 0.26]
    ColorPreview: [0.75, 0.43]
    ShakeErrorExample: [0.75, 0.21]
```

The most similar is DateTimePicker. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) | react-flatpickr | React | 71.0 | Both are text fields. Both can appear only sometimes, and have a text field that can change a value and hold a value. | — |
| [Input](../rhodist-pilot-headlessui/playground-react-input.md) | playground-react | React | 58.0 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one can appear only sometimes and show content, and has room for content. |
| [TextFieldMandatoryWithHelper](../rhodist-pilot-spark-android/spark-catalog-textfieldmandatorywithhelper.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one can appear only sometimes and show content, and has room for content. |
| [TextFieldUIView](../rhodist-pilot-spark-ios/spark-textfielduiview.md) | Spark | UIKit | 75.0 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one can appear only sometimes and show content, and has room for content. |
| [TextFieldWithCounter](../rhodist-pilot-spark-android/spark-catalog-textfieldwithcounter.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one can appear only sometimes and show content, and has room for content. |
| [TextFieldWithState](../rhodist-pilot-spark-android/spark-catalog-textfieldwithstate.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one can appear only sometimes and show content, and has room for content. |
| [ColorPreview](../rhodist-pilot-naive-ui/naive-ui-colorpreview.md) | naive-ui | Vue | 65.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one can appear only sometimes and show content, and has room for content. Only ColorPreview has text. |
| [ShakeErrorExample](../rhodist-pilot-spark-android/spark-catalog-shakeerrorexample.md) | spark-catalog | Jetpack Compose | 52.3 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one can appear only sometimes and show content, and has room for content. Only ShakeErrorExample has text. |
