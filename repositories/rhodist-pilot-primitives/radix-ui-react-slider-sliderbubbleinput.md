---
name: SliderBubbleInput
repository: rhodist-pilot/primitives
source: packages/react/slider/src/slider.tsx
framework: React
written or installed: written
owner: none
score: 71.87
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - form integration
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.6.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SliderBubbleInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SliderBubbleInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SliderBubbleInput"]{1.0000, 1.0000, 0.8333, 0.0714, 0.7692, 0.5000, 0.6325, 1.0000, 0.0000, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeSlider, onInput. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Code Quality

- **File size.** The component is 858 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 27 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.input"] --> c["SliderBubbleInput"]
```

## Similarity

```mermaid
quadrantChart
    title SliderBubbleInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SliderBubbleInput: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCronExpressionInput: [0.65, 0.43]
    Input: [0.63, 0.27]
    TextFieldMandatoryWithHelper: [0.63, 0.23]
    TextFieldUIView: [0.63, 0.55]
    TextFieldWithCounter: [0.63, 0.23]
    TextFieldWithState: [0.63, 0.23]
    ComboboxInput: [0.59, 0.47]
    DateTimePicker: [0.59, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzCronExpressionInput](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcronexpressioninput.md) | ng-zorro-antd | Angular | 67.7 | Both are text fields. Both have a text field that can work in a form, change a value and hold a value. | Only NzCronExpressionInput has a text field that can react to focus and be disabled. |
| [Input](../rhodist-pilot-headlessui/playground-react-input.md) | playground-react | React | 58.0 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can work in a form. |
| [TextFieldMandatoryWithHelper](../rhodist-pilot-spark-android/spark-catalog-textfieldmandatorywithhelper.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can work in a form. |
| [TextFieldUIView](../rhodist-pilot-spark-ios/spark-textfielduiview.md) | Spark | UIKit | 75.0 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can work in a form. |
| [TextFieldWithCounter](../rhodist-pilot-spark-android/spark-catalog-textfieldwithcounter.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can work in a form. |
| [TextFieldWithState](../rhodist-pilot-spark-android/spark-catalog-textfieldwithstate.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can work in a form. |
| [ComboboxInput](../rhodist-pilot-bits-ui/bits-ui-comboboxinput.md) | bits-ui | Svelte | 69.9 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can work in a form. Only ComboboxInput can appear only sometimes and show content, and has room for content. |
| [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) | react-flatpickr | React | 71.0 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can work in a form. Only DateTimePicker can appear only sometimes and show content, and has room for content. |
