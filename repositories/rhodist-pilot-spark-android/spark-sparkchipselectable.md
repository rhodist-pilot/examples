---
name: SparkChipSelectable
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 85.28
findings:
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - semantic elements
  - simple functions
  - small files
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SparkChipSelectable

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkChipSelectable
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkChipSelectable"]{0.8333, 1.0000, 0.7813, 0.8820, 0.8923, 0.0000, 0.8083, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **File size.** The component is 1248 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Documentation

- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: selected, contentColor. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkChipSelectable"] --> u0["ChipSelectable"]
```

**Components built on SparkChipSelectable**

- [ChipSelectable](spark-chipselectable.md)

## Similarity

```mermaid
quadrantChart
    title SparkChipSelectable
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkChipSelectable: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkTab: [0.33, 0.53]
    Tab · material3: [0.31, 0.50]
    Tab · spark: [0.30, 0.56]
    Day: [0.26, 0.23]
    SelectableChip: [0.26, 0.20]
    Year: [0.26, 0.25]
    CalendarCell: [0.25, 0.23]
    RangeCalendarCell: [0.25, 0.23]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkTab](spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both can be selected, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [Tab · material3](../compose-material3/material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both can be selected, be disabled, be pressed and show content. | Only Tab · material3 can appear only sometimes. Not found in this one: what it is for. |
| [Tab · spark](spark-tab.md) | spark | Jetpack Compose | 89.1 | Both can be selected, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [Day](../compose-material3/material3-day.md) | material3 | Jetpack Compose | 69.3 | Both can be selected, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [SelectableChip](../compose-material3/material3-selectablechip.md) | material3 | Jetpack Compose | 67.4 | Both can be selected, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [Year](../compose-material3/material3-year.md) | material3 | Jetpack Compose | 70.2 | Both can be selected, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [CalendarCell](../rhodist-pilot-bits-ui/bits-ui-calendarcell.md) | bits-ui | Svelte | 69.1 | Both can be selected, be disabled and show content. | Only this one can be pressed. Only CalendarCell can appear only sometimes. Not found in this one: what it is for. |
| [RangeCalendarCell](../rhodist-pilot-bits-ui/bits-ui-rangecalendarcell.md) | bits-ui | Svelte | 69.1 | Both can be selected, be disabled and show content. | Only this one can be pressed. Only RangeCalendarCell can appear only sometimes. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
