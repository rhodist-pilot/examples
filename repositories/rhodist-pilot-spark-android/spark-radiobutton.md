---
name: RadioButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/toggles/RadioButton.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 89.32
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - SparkRadioButton
  - Standalone
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# RadioButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["RadioButton"]{1.0000, 1.0000, 0.8750, 0.6875, 0.8923, 0.3334, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 2 found. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkRadioButton"] --> c["RadioButton"]
```

## Similarity

```mermaid
quadrantChart
    title RadioButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioButton: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkRadioButton: [0.89, 0.35]
    Standalone: [0.89, 0.49]
    RadioButtonLabelled: [0.73, 0.44]
    RadioButtonContentSideExample: [0.68, 0.11]
    ConfiguredRadioButton: [0.68, 0.14]
    RadioTrigger: [0.63, 0.15]
    WaRadio: [0.54, 0.31]
    RadioGroupOption: [0.52, 0.33]
```

The most similar is SparkRadioButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkRadioButton](spark-sparkradiobutton.md) | spark | Jetpack Compose | 80.3 | Both are radio buttons. Both have a radio button that can be selected, be pressed, be disabled and change a value. | — |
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
