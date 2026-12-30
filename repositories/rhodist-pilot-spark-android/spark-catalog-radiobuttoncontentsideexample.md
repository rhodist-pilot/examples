---
name: RadioButtonContentSideExample
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/RadioButtonExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 65.81
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - style overrides
  - test existence
  - text overflow handling
  - usage examples
  - usage guidance
very similar components:
  - ConfiguredRadioButton
  - RadioButtonLabelled
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# RadioButtonContentSideExample

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioButtonContentSideExample
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["RadioButtonContentSideExample"]{1.0000, 1.0000, 0.5000, 0.5000, 0.0000, 0.0000, 1.0000, 1.0000, 0.6667, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RadioButtonLabelled"] --> c["RadioButtonContentSideExample"]
```

## Similarity

```mermaid
quadrantChart
    title RadioButtonContentSideExample
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioButtonContentSideExample: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfiguredRadioButton: [0.86, 0.53]
    RadioButtonLabelled: [0.83, 0.83]
    RadioButton: [0.68, 0.89]
    SparkRadioButton: [0.68, 0.74]
    Standalone: [0.68, 0.89]
    RadioTrigger: [0.53, 0.54]
    WaRadio: [0.50, 0.70]
    SegmentedControl.Item: [0.49, 0.75]
```

The most similar is ConfiguredRadioButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ConfiguredRadioButton](spark-catalog-configuredradiobutton.md) | spark-catalog | Jetpack Compose | 67.4 | Both are radio buttons. Both have a radio button that can be marked invalid, be selected, be pressed and be disabled. | Only ConfiguredRadioButton can appear only sometimes. |
| [RadioButtonLabelled](spark-radiobuttonlabelled.md) | spark | Jetpack Compose | 85.6 | Both are radio buttons. Both have a radio button that can be marked invalid, be selected, be pressed and be disabled. | Only this one has text. |
| [RadioButton](spark-radiobutton.md) | spark | Jetpack Compose | 89.3 | Both are radio buttons. Both have a radio button that can be selected, be pressed, be disabled and change a value. | Only this one has a radio button that can be marked invalid, and has text that can show content. |
| [SparkRadioButton](spark-sparkradiobutton.md) | spark | Jetpack Compose | 80.3 | Both are radio buttons. Both have a radio button that can be selected, be pressed, be disabled and change a value. | Only this one has a radio button that can be marked invalid, and has text that can show content. |
| [Standalone](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) | spark | Jetpack Compose | 89.0 | Both are radio buttons. Both have a radio button that can be selected, be pressed, be disabled and change a value. | Only this one has a radio button that can be marked invalid, and has text that can show content. |
| [RadioTrigger](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiotrigger.md) | @radix-ui/react-radio-group | React | 68.2 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can be marked invalid and be selected, and has text that can show content. Only RadioTrigger has a radio button that can hold a value. |
| [WaRadio](../rhodist-pilot-webawesome/awesome-me-webawesome-waradio.md) | @awesome.me/webawesome | Lit | 78.0 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can be marked invalid and be selected, and has text that can show content. Only WaRadio has a radio button that can take focus, and has room for content in a radio button and text in a radio button. |
| [SegmentedControl.Item](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-item.md) | @spark-ui/components | React | 80.7 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can be marked invalid and be selected, and has text. Only SegmentedControl.Item can work in a form and hold a value, and has a radio button that can take focus. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
