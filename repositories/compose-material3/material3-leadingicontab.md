---
name: LeadingIconTab
repository: compose/material3
source: commonMain/androidx/compose/material3/Tab.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 75.4
findings:
  - component description
  - controlled uncontrolled support
  - few hardcoded values
  - few runtime dependencies
  - few todos
  - input defaults
  - input naming
  - semantic elements
  - simple functions
  - small files
  - spacing tokens
  - theme compatibility
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# LeadingIconTab

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LeadingIconTab
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["LeadingIconTab"]{0.7500, 0.5600, 0.7667, 0.5714, 0.5477, 0.6250, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Design Token Compliance

- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 5 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 1190 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 20. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: text (slot), icon (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ProvideTextStyle"] --> c["LeadingIconTab"]
  p1["TabTransition"] --> c
```

## Similarity

```mermaid
quadrantChart
    title LeadingIconTab
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LeadingIconTab: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkTab: [0.33, 0.69]
    Tab · material3: [0.31, 0.67]
    Tab · spark: [0.30, 0.73]
    Day: [0.26, 0.40]
    SelectableChip: [0.26, 0.37]
    Year: [0.26, 0.41]
    CalendarCell: [0.25, 0.39]
    RangeCalendarCell: [0.25, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkTab](../rhodist-pilot-spark-android/spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both can be selected, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [Tab · material3](material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both can be selected, be disabled, be pressed and show content. | Only Tab · material3 can appear only sometimes. Not found in this one: what it is for. |
| [Tab · spark](../rhodist-pilot-spark-android/spark-tab.md) | spark | Jetpack Compose | 89.1 | Both can be selected, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [Day](material3-day.md) | material3 | Jetpack Compose | 69.3 | Both can be selected, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [SelectableChip](material3-selectablechip.md) | material3 | Jetpack Compose | 67.4 | Both can be selected, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [Year](material3-year.md) | material3 | Jetpack Compose | 70.2 | Both can be selected, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [CalendarCell](../rhodist-pilot-bits-ui/bits-ui-calendarcell.md) | bits-ui | Svelte | 69.1 | Both can be selected, be disabled and show content. | Only this one can be pressed. Only CalendarCell can appear only sometimes. Not found in this one: what it is for. |
| [RangeCalendarCell](../rhodist-pilot-bits-ui/bits-ui-rangecalendarcell.md) | bits-ui | Svelte | 69.1 | Both can be selected, be disabled and show content. | Only this one can be pressed. Only RangeCalendarCell can appear only sometimes. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
