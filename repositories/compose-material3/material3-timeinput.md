---
name: TimeInput
repository: compose/material3
source: commonMain/androidx/compose/material3/TimePicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 80.2
findings:
  - component description
  - composed content
  - few runtime dependencies
  - few todos
  - import hygiene
  - loading state handling
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TimeInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TimeInput
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["TimeInput"]{1.0000, 1.0000, 0.5714, 0.5477, 0.5417, 1.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 2020 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 16. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["TimeInputImpl"] --> c["TimeInput"]
```

## Similarity

```mermaid
quadrantChart
    title TimeInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TimeInput: [0.93, 0.50] radius: 8, color: #1a7f37
    TimeInputImpl: [0.71, 0.28]
    HorizontalPeriodToggle: [0.66, 0.35]
    PeriodToggleImpl: [0.66, 0.35]
    VerticalPeriodToggle: [0.66, 0.35]
    ToggleItem: [0.59, 0.31]
    HorizontalClockDisplay: [0.51, 0.03]
    HorizontalTimePicker: [0.51, 0.41]
    VerticalClockDisplay: [0.51, 0.10]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TimeInputImpl](material3-timeinputimpl.md) | material3 | Jetpack Compose | 67.0 | Both can appear only sometimes, and have a button that can be selected, show content and be pressed. | Not found in either: what it is for. |
| [HorizontalPeriodToggle](material3-horizontalperiodtoggle.md) | material3 | Jetpack Compose | 70.9 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Only this one can appear only sometimes, and has text. Not found in either: what it is for. |
| [PeriodToggleImpl](material3-periodtoggleimpl.md) | material3 | Jetpack Compose | 71.4 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Only this one can appear only sometimes, and has text. Not found in either: what it is for. |
| [VerticalPeriodToggle](material3-verticalperiodtoggle.md) | material3 | Jetpack Compose | 70.9 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Only this one can appear only sometimes, and has text. Not found in either: what it is for. |
| [ToggleItem](material3-toggleitem.md) | material3 | Jetpack Compose | 69.1 | Both have a button that can be selected, show content and be pressed. | Only this one can appear only sometimes, and has text in a button and text. Only ToggleItem has room for content in a button. Not found in this one: what it is for. |
| [HorizontalClockDisplay](material3-horizontalclockdisplay.md) | material3 | Jetpack Compose | 50.6 | Both can appear only sometimes, and have a button that can be selected, show content and be pressed. | Only HorizontalClockDisplay has text that can carry a label. Not found in either: what it is for. |
| [HorizontalTimePicker](material3-horizontaltimepicker.md) | material3 | Jetpack Compose | 74.7 | Both can appear only sometimes, and have a button that can be selected, show content and be pressed. | Only HorizontalTimePicker has text that can carry a label. Not found in either: what it is for. |
| [VerticalClockDisplay](material3-verticalclockdisplay.md) | material3 | Jetpack Compose | 56.1 | Both can appear only sometimes, and have a button that can be selected, show content and be pressed. | Only VerticalClockDisplay has text that can carry a label. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
