---
name: SegmentWrapper
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/segmentedcontrol/SegmentedControl.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 72.11
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - input documentation
  - input naming
  - semantic elements
  - small files
  - spacing tokens
  - theme compatibility
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SegmentWrapper

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SegmentWrapper
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["SegmentWrapper"]{0.7500, 0.6022, 0.7857, 0.3750, 0.8923, 0.0000, 0.8333, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: selected, onClick, modifier, paddingValues, rippleColor, content. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Design Token Compliance

- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

#### Code Quality

- **File size.** The component is 930 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SegmentWrapper
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SegmentWrapper: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkTab: [0.33, 0.75]
    Tab · material3: [0.31, 0.72]
    Tab · spark: [0.30, 0.78]
    Day: [0.26, 0.45]
    SelectableChip: [0.26, 0.42]
    Year: [0.26, 0.47]
    CalendarCell: [0.25, 0.45]
    RangeCalendarCell: [0.25, 0.45]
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
