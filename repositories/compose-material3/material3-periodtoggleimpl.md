---
name: PeriodToggleImpl
repository: compose/material3
source: commonMain/androidx/compose/material3/TimePicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 71.44
findings:
  - component description
  - composed content
  - few runtime dependencies
  - few todos
  - import hygiene
  - input documentation
  - loading state handling
  - simple functions
  - small files
  - text overflow handling
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# PeriodToggleImpl

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PeriodToggleImpl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PeriodToggleImpl"]{1.0000, 1.0000, 1.0000, 0.0000, 0.4286, 0.5417, 1.0000, 0.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, state, colors, measurePolicy, startShape, endShape. _Effort: small._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 2020 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 16. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["ToggleItem"] --> c["PeriodToggleImpl"]
  c --> u0["HorizontalPeriodToggle"]
  c --> u1["VerticalPeriodToggle"]
```

**Components built on PeriodToggleImpl**

- [HorizontalPeriodToggle](material3-horizontalperiodtoggle.md)
- [VerticalPeriodToggle](material3-verticalperiodtoggle.md)

## Similarity

```mermaid
quadrantChart
    title PeriodToggleImpl
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PeriodToggleImpl: [0.93, 0.50] radius: 8, color: #1a7f37
    HorizontalPeriodToggle: [0.71, 0.49]
    VerticalPeriodToggle: [0.71, 0.49]
    TimeInput: [0.66, 0.65]
    TimeInputImpl: [0.66, 0.43]
    ToggleItem: [0.62, 0.46]
    HorizontalClockDisplay: [0.47, 0.15]
    HorizontalTimePicker: [0.47, 0.55]
    VerticalClockDisplay: [0.47, 0.25]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [HorizontalPeriodToggle](material3-horizontalperiodtoggle.md) | material3 | Jetpack Compose | 70.9 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Not found in either: what it is for. |
| [VerticalPeriodToggle](material3-verticalperiodtoggle.md) | material3 | Jetpack Compose | 70.9 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Not found in either: what it is for. |
| [TimeInput](material3-timeinput.md) | material3 | Jetpack Compose | 80.2 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Only TimeInput can appear only sometimes, and has text. Not found in either: what it is for. |
| [TimeInputImpl](material3-timeinputimpl.md) | material3 | Jetpack Compose | 67.0 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Only TimeInputImpl can appear only sometimes, and has text. Not found in either: what it is for. |
| [ToggleItem](material3-toggleitem.md) | material3 | Jetpack Compose | 69.1 | Both have a button that can be selected, show content and be pressed. | Only this one has text in a button. Only ToggleItem has room for content in a button. Not found in this one: what it is for. |
| [HorizontalClockDisplay](material3-horizontalclockdisplay.md) | material3 | Jetpack Compose | 50.6 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Only HorizontalClockDisplay can appear only sometimes, and has text that can carry a label. Not found in either: what it is for. |
| [HorizontalTimePicker](material3-horizontaltimepicker.md) | material3 | Jetpack Compose | 74.7 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Only HorizontalTimePicker can appear only sometimes, and has text that can carry a label. Not found in either: what it is for. |
| [VerticalClockDisplay](material3-verticalclockdisplay.md) | material3 | Jetpack Compose | 56.1 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Only VerticalClockDisplay can appear only sometimes, and has text that can carry a label. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
