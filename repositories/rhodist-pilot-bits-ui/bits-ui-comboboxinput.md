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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, ref, child. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 158.2 KB of code from outside its repository, most of it from runed, @floating-ui/core, @floating-ui/dom. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 47652 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
