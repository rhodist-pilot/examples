---
name: VerticalPeriodToggle
repository: compose/material3
source: commonMain/androidx/compose/material3/TimePicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 70.92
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
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# VerticalPeriodToggle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title VerticalPeriodToggle
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["VerticalPeriodToggle"]{1.0000, 1.0000, 0.0000, 0.4286, 0.5417, 1.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, state, colors. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 2020 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 16 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["PeriodToggleImpl"] --> c["VerticalPeriodToggle"]
  c --> u0["TimeInputImpl"]
  c --> u1["VerticalClockDisplay"]
```

**Components built on VerticalPeriodToggle**

- [TimeInputImpl](material3-timeinputimpl.md)
- [VerticalClockDisplay](material3-verticalclockdisplay.md)

## Similarity

```mermaid
quadrantChart
    title VerticalPeriodToggle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    VerticalPeriodToggle: [0.93, 0.50] radius: 8, color: #1a7f37
    HorizontalPeriodToggle: [0.71, 0.50]
    PeriodToggleImpl: [0.71, 0.51]
    TimeInput: [0.66, 0.65]
    TimeInputImpl: [0.66, 0.43]
    ToggleItem: [0.62, 0.47]
    HorizontalClockDisplay: [0.47, 0.16]
    HorizontalTimePicker: [0.47, 0.56]
    VerticalClockDisplay: [0.47, 0.25]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [HorizontalPeriodToggle](material3-horizontalperiodtoggle.md) | material3 | Jetpack Compose | 70.9 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Not found in either: what it is for. |
| [PeriodToggleImpl](material3-periodtoggleimpl.md) | material3 | Jetpack Compose | 71.4 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Not found in either: what it is for. |
| [TimeInput](material3-timeinput.md) | material3 | Jetpack Compose | 80.2 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Only TimeInput can appear only sometimes, and has text. Not found in either: what it is for. |
| [TimeInputImpl](material3-timeinputimpl.md) | material3 | Jetpack Compose | 67.0 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Only TimeInputImpl can appear only sometimes, and has text. Not found in either: what it is for. |
| [ToggleItem](material3-toggleitem.md) | material3 | Jetpack Compose | 69.1 | Both have a button that can be selected, show content and be pressed. | Only this one has text in a button. Only ToggleItem has room for content in a button. Not found in this one: what it is for. |
| [HorizontalClockDisplay](material3-horizontalclockdisplay.md) | material3 | Jetpack Compose | 50.6 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Only HorizontalClockDisplay can appear only sometimes, and has text that can carry a label. Not found in either: what it is for. |
| [HorizontalTimePicker](material3-horizontaltimepicker.md) | material3 | Jetpack Compose | 74.7 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Only HorizontalTimePicker can appear only sometimes, and has text that can carry a label. Not found in either: what it is for. |
| [VerticalClockDisplay](material3-verticalclockdisplay.md) | material3 | Jetpack Compose | 56.1 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Only VerticalClockDisplay can appear only sometimes, and has text that can carry a label. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
