---
name: ConfiguredRadioButton
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/toggles/RadioButtonConfigurator.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 67.44
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - form field name
  - form integration
  - input documentation
  - test existence
  - text overflow handling
  - usage examples
  - usage guidance
very similar components:
  - RadioButtonContentSideExample
  - RadioButtonLabelled
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ConfiguredRadioButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ConfiguredRadioButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ConfiguredRadioButton"]{0.7500, 1.0000, 0.8750, 0.3750, 0.0000, 0.0000, 1.0000, 1.0000, 0.6667, 1.0000, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, label, onClick, selected, isEnabled. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["RadioButtonLabelled"] --> c["ConfiguredRadioButton"]
```

## Similarity

```mermaid
quadrantChart
    title ConfiguredRadioButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ConfiguredRadioButton: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioButtonContentSideExample: [0.86, 0.47]
    RadioButtonLabelled: [0.82, 0.80]
    RadioButton: [0.68, 0.86]
    SparkRadioButton: [0.68, 0.71]
    Standalone: [0.68, 0.86]
    RadioTrigger: [0.53, 0.51]
    WaRadio: [0.51, 0.68]
    SegmentedControl.Item: [0.50, 0.72]
```

The most similar is RadioButtonContentSideExample. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RadioButtonContentSideExample](spark-catalog-radiobuttoncontentsideexample.md) | spark-catalog | Jetpack Compose | 65.8 | Both are radio buttons. Both have a radio button that can be marked invalid, be selected, be pressed and be disabled. | Only this one can appear only sometimes. |
| [RadioButtonLabelled](spark-radiobuttonlabelled.md) | spark | Jetpack Compose | 85.6 | Both are radio buttons. Both have a radio button that can be marked invalid, be selected, be pressed and be disabled. | Only this one can appear only sometimes, and has text. |
| [RadioButton](spark-radiobutton.md) | spark | Jetpack Compose | 89.3 | Both are radio buttons. Both have a radio button that can be selected, be pressed, be disabled and change a value. | Only this one can appear only sometimes, has a radio button that can be marked invalid, and has text that can show content. |
| [SparkRadioButton](spark-sparkradiobutton.md) | spark | Jetpack Compose | 80.3 | Both are radio buttons. Both have a radio button that can be selected, be pressed, be disabled and change a value. | Only this one can appear only sometimes, has a radio button that can be marked invalid, and has text that can show content. |
| [Standalone](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) | spark | Jetpack Compose | 89.0 | Both are radio buttons. Both have a radio button that can be selected, be pressed, be disabled and change a value. | Only this one can appear only sometimes, has a radio button that can be marked invalid, and has text that can show content. |
| [RadioTrigger](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiotrigger.md) | @radix-ui/react-radio-group | React | 68.2 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can be marked invalid and be selected, and has text that can show content. Only RadioTrigger has a radio button that can hold a value. |
| [WaRadio](../rhodist-pilot-webawesome/awesome-me-webawesome-waradio.md) | @awesome.me/webawesome | Lit | 78.0 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can be marked invalid and be selected, and has text that can show content. Only WaRadio has a radio button that can take focus, and has room for content in a radio button and text in a radio button. |
| [SegmentedControl.Item](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-item.md) | @spark-ui/components | React | 80.7 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can be marked invalid and be selected, and has text. Only SegmentedControl.Item can work in a form and hold a value, and has a radio button that can take focus. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
