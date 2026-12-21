---
name: VerticalAlignmentExample
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/SwitchExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 66.06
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
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# VerticalAlignmentExample

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title VerticalAlignmentExample
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["VerticalAlignmentExample"]{1.0000, 1.0000, 0.5000, 0.5000, 0.0000, 0.0000, 1.0000, 1.0000, 0.6667, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SwitchLabelled"] --> c["VerticalAlignmentExample"]
```

## Similarity

```mermaid
quadrantChart
    title VerticalAlignmentExample
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    VerticalAlignmentExample: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfiguredSwitch: [0.66, 0.52]
    SwitchLabelled: [0.63, 0.91]
    SparkSwitch: [0.59, 0.77]
    Standalone: [0.59, 0.93]
    Switch · spark: [0.59, 0.94]
    SwitchPair: [0.59, 0.47]
    IconToggleButton: [0.57, 0.84]
    Switch · rc-component/switch: [0.43, 0.71]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ConfiguredSwitch](spark-catalog-configuredswitch.md) | spark-catalog | Jetpack Compose | 67.4 | Both have a switch that can be disabled, change a value and be on or off, and have text that can show content. | Only ConfiguredSwitch can appear only sometimes. Not found in this one: what it is for. |
| [SwitchLabelled](spark-switchlabelled.md) | spark | Jetpack Compose | 91.0 | Both have a switch that can be disabled, change a value and be on or off. | Only this one has text. Not found in this one: what it is for. |
| [SparkSwitch](spark-sparkswitch.md) | spark | Jetpack Compose | 82.4 | Both have a switch that can be disabled, change a value and be on or off. | Only this one has text that can show content, and has room for content. Not found in this one: what it is for. |
| [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) | spark | Jetpack Compose | 91.9 | Both have a switch that can be disabled, change a value and be on or off. | Only this one has text that can show content, and has room for content. Not found in this one: what it is for. |
| [Switch · spark](spark-switch.md) | spark | Jetpack Compose | 92.2 | Both have a switch that can be disabled, change a value and be on or off. | Only this one has text that can show content, and has room for content. Not found in this one: what it is for. |
| [SwitchPair](spark-catalog-switchpair.md) | spark-catalog | Jetpack Compose | 64.4 | Both have a switch that can be disabled, change a value and be on or off. | Only this one has text that can show content, and has room for content. Not found in this one: what it is for. |
| [IconToggleButton](spark-icontogglebutton.md) | spark | Jetpack Compose | 86.5 | Both have a switch that can be disabled, change a value and be on or off. | Only this one has text that can show content, and has room for content. Only IconToggleButton has room for content in a switch. Not found in this one: what it is for. |
| [Switch · @rc-component/switch](../react-component-switch/rc-component-switch-switch.md) | @rc-component/switch | React | 78.5 | Both have a switch that can be disabled, change a value and be on or off, and have text that can show content. | Only this one has text and room for content. Only Switch · @rc-component/switch has a switch that can respond to keys and be pressed, and has text in a switch. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
