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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, style, enabled, chipText, intent, icon, selected, closable, onClick. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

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
