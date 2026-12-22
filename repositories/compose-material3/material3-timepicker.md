---
name: TimePicker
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
rhodist version: source-28849daf2d67
---

# TimePicker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TimePicker
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["TimePicker"]{1.0000, 1.0000, 0.5714, 0.5477, 0.5417, 1.0000, 0.5000, 0.7500, 1.0000}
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
  p0["HorizontalTimePicker"] --> c["TimePicker"]
  p1["LaunchedEffect"] --> c
  p2["VerticalTimePicker"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TimePicker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TimePicker: [0.93, 0.50] radius: 8, color: #1a7f37
    HorizontalClockDisplay: [0.56, 0.03]
    HorizontalTimePicker: [0.56, 0.41]
    VerticalClockDisplay: [0.56, 0.10]
    VerticalTimePicker: [0.56, 0.41]
    TimeInput: [0.50, 0.50]
    TimeInputImpl: [0.50, 0.28]
    HorizontalPeriodToggle: [0.46, 0.35]
    PeriodToggleImpl: [0.46, 0.35]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [HorizontalClockDisplay](material3-horizontalclockdisplay.md) | material3 | Jetpack Compose | 50.6 | Both have a button that can be selected, show content and be pressed, and have text that can carry a label. | Not found in either: what it is for. |
| [HorizontalTimePicker](material3-horizontaltimepicker.md) | material3 | Jetpack Compose | 74.7 | Both have a button that can be selected, show content and be pressed, and have text that can carry a label. | Not found in either: what it is for. |
| [VerticalClockDisplay](material3-verticalclockdisplay.md) | material3 | Jetpack Compose | 56.1 | Both have a button that can be selected, show content and be pressed, and have text that can carry a label. | Not found in either: what it is for. |
| [VerticalTimePicker](material3-verticaltimepicker.md) | material3 | Jetpack Compose | 74.7 | Both have a button that can be selected, show content and be pressed, and have text that can carry a label. | Not found in either: what it is for. |
| [TimeInput](material3-timeinput.md) | material3 | Jetpack Compose | 80.2 | Both can appear only sometimes, and have a button that can be selected, show content and be pressed. | Only this one has text that can carry a label. Not found in either: what it is for. |
| [TimeInputImpl](material3-timeinputimpl.md) | material3 | Jetpack Compose | 67.0 | Both can appear only sometimes, and have a button that can be selected, show content and be pressed. | Only this one has text that can carry a label. Not found in either: what it is for. |
| [HorizontalPeriodToggle](material3-horizontalperiodtoggle.md) | material3 | Jetpack Compose | 70.9 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Only this one can appear only sometimes, and has text that can carry a label. Not found in either: what it is for. |
| [PeriodToggleImpl](material3-periodtoggleimpl.md) | material3 | Jetpack Compose | 71.4 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Only this one can appear only sometimes, and has text that can carry a label. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
