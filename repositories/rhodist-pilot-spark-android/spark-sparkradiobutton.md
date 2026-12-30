---
name: SparkRadioButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/toggles/RadioButton.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 80.3
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - form field name
  - form integration
  - input documentation
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - RadioButton
  - Standalone
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkRadioButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkRadioButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkRadioButton"]{0.7895, 1.0000, 0.8750, 0.4375, 0.8923, 0.0000, 1.0000, 1.0000, 1.0000, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: selected, onClick, modifier, intent, enabled, interactionSource. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 2 usage examples. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkRadioButton"] --> u0["RadioButton"]
  c --> u1["Standalone"]
```

**Components built on SparkRadioButton**

- [RadioButton](spark-radiobutton.md)
- [Standalone](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md)

## Similarity

```mermaid
quadrantChart
    title SparkRadioButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkRadioButton: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioButton: [0.89, 0.65]
    Standalone: [0.89, 0.64]
    RadioButtonLabelled: [0.73, 0.59]
    RadioButtonContentSideExample: [0.68, 0.26]
    ConfiguredRadioButton: [0.68, 0.29]
    RadioTrigger: [0.63, 0.30]
    WaRadio: [0.54, 0.46]
    RadioGroupOption: [0.52, 0.48]
```

The most similar is RadioButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RadioButton](spark-radiobutton.md) | spark | Jetpack Compose | 89.3 | Both are radio buttons. Both have a radio button that can be selected, be pressed, be disabled and change a value. | — |
| [Standalone](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) | spark | Jetpack Compose | 89.0 | Both are radio buttons. Both have a radio button that can be selected, be pressed, be disabled and change a value. | — |
| [RadioButtonLabelled](spark-radiobuttonlabelled.md) | spark | Jetpack Compose | 85.6 | Both are radio buttons. Both have a radio button that can be selected, be pressed, be disabled and change a value. | Only RadioButtonLabelled can show content, has a radio button that can be marked invalid, and has room for content. |
| [RadioButtonContentSideExample](spark-catalog-radiobuttoncontentsideexample.md) | spark-catalog | Jetpack Compose | 65.8 | Both are radio buttons. Both have a radio button that can be selected, be pressed, be disabled and change a value. | Only RadioButtonContentSideExample has a radio button that can be marked invalid, and has text that can show content. |
| [ConfiguredRadioButton](spark-catalog-configuredradiobutton.md) | spark-catalog | Jetpack Compose | 67.4 | Both are radio buttons. Both have a radio button that can be selected, be pressed, be disabled and change a value. | Only ConfiguredRadioButton can appear only sometimes, has a radio button that can be marked invalid, and has text that can show content. |
| [RadioTrigger](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiotrigger.md) | @radix-ui/react-radio-group | React | 68.2 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can be selected. Only RadioTrigger has a radio button that can hold a value and show content. |
| [WaRadio](../rhodist-pilot-webawesome/awesome-me-webawesome-waradio.md) | @awesome.me/webawesome | Lit | 78.0 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can be selected. Only WaRadio has a radio button that can show content and take focus, and has room for content in a radio button. |
| [RadioGroupOption](../rhodist-pilot-headlessui/headlessui-vue-radiogroupoption.md) | @headlessui/vue | Vue | 79.1 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can be selected. Only RadioGroupOption has a radio button that can carry a description, carry a label and react to focus. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
