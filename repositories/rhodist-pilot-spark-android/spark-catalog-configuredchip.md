---
name: ConfiguredChip
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/chips/ChipsConfigurator.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 72.31
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ConfiguredChip

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ConfiguredChip
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ConfiguredChip"]{1.0000, 1.0000, 0.8750, 0.3750, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, style, enabled, chipText, intent, icon, selected, closable, onClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["ChipSelectable"] --> c["ConfiguredChip"]
```

## Similarity

```mermaid
quadrantChart
    title ConfiguredChip
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ConfiguredChip: [0.93, 0.50] radius: 8, color: #1a7f37
    Tab · material3: [0.35, 0.72]
    SparkTab: [0.31, 0.74]
    Tab · spark: [0.29, 0.78]
    CalendarCell: [0.28, 0.45]
    RangeCalendarCell: [0.28, 0.45]
    ChipSelectable: [0.26, 0.79]
    TimeInput: [0.25, 0.63]
    TimeInputImpl: [0.25, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Tab · material3](../compose-material3/material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both can be selected, be disabled, be pressed and appear only sometimes. | Not found in this one: what it is for. |
| [SparkTab](spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both can be selected, be disabled, be pressed and show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [Tab · spark](spark-tab.md) | spark | Jetpack Compose | 89.1 | Both can be selected, be disabled, be pressed and show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [CalendarCell](../rhodist-pilot-bits-ui/bits-ui-calendarcell.md) | bits-ui | Svelte | 69.1 | Both can be selected, be disabled, appear only sometimes and show content. | Only this one can be pressed. Not found in this one: what it is for. |
| [RangeCalendarCell](../rhodist-pilot-bits-ui/bits-ui-rangecalendarcell.md) | bits-ui | Svelte | 69.1 | Both can be selected, be disabled, appear only sometimes and show content. | Only this one can be pressed. Not found in this one: what it is for. |
| [ChipSelectable](spark-chipselectable.md) | spark | Jetpack Compose | 89.9 | Both can be selected, be disabled, be pressed and appear only sometimes. | Not found in either: what it is for. |
| [TimeInput](../compose-material3/material3-timeinput.md) | material3 | Jetpack Compose | 80.2 | Both can be selected, be pressed, appear only sometimes and show content. | Only this one can be disabled. Only TimeInput has text in a button. Not found in either: what it is for. |
| [TimeInputImpl](../compose-material3/material3-timeinputimpl.md) | material3 | Jetpack Compose | 67.0 | Both can be selected, be pressed, appear only sometimes and show content. | Only this one can be disabled. Only TimeInputImpl has text in a button. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
