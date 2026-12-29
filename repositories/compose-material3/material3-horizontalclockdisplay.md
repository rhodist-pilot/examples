---
name: HorizontalClockDisplay
repository: compose/material3
source: commonMain/androidx/compose/material3/TimePicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 50.58
findings:
  - component description
  - composed content
  - element access
  - few hardcoded values
  - few runtime dependencies
  - few todos
  - import hygiene
  - input documentation
  - loading state handling
  - rtl layout awareness
  - simple functions
  - small files
  - spacing tokens
  - style overrides
  - theme compatibility
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# HorizontalClockDisplay

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title HorizontalClockDisplay
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["HorizontalClockDisplay"]{0.4886, 0.7500, 0.0000, 0.4286, 0.5417, 1.0000, 0.0000, 0.5000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: state, colors. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Right-to-left layout.** The layout has 1 style fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Design Token Compliance

- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 2020 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 16 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ClockDisplayNumbers"] --> c["HorizontalClockDisplay"]
  p1["HorizontalPeriodToggle"] --> c
  c --> u0["HorizontalTimePicker"]
```

**Components built on HorizontalClockDisplay**

- [HorizontalTimePicker](material3-horizontaltimepicker.md)

## Similarity

```mermaid
quadrantChart
    title HorizontalClockDisplay
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    HorizontalClockDisplay: [0.93, 0.50] radius: 8, color: #1a7f37
    HorizontalTimePicker: [0.57, 0.90]
    VerticalClockDisplay: [0.57, 0.59]
    VerticalTimePicker: [0.57, 0.90]
    TimePicker: [0.56, 0.97]
    TimeInput: [0.51, 0.97]
    TimeInputImpl: [0.51, 0.77]
    HorizontalPeriodToggle: [0.47, 0.84]
    PeriodToggleImpl: [0.47, 0.85]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [HorizontalTimePicker](material3-horizontaltimepicker.md) | material3 | Jetpack Compose | 74.7 | Both have a button that can be selected, show content and be pressed, and have text that can carry a label. | Not found in either: what it is for. |
| [VerticalClockDisplay](material3-verticalclockdisplay.md) | material3 | Jetpack Compose | 56.1 | Both have a button that can be selected, show content and be pressed, and have text that can carry a label. | Not found in either: what it is for. |
| [VerticalTimePicker](material3-verticaltimepicker.md) | material3 | Jetpack Compose | 74.7 | Both have a button that can be selected, show content and be pressed, and have text that can carry a label. | Not found in either: what it is for. |
| [TimePicker](material3-timepicker.md) | material3 | Jetpack Compose | 80.2 | Both have a button that can be selected, show content and be pressed, and have text that can carry a label. | Not found in either: what it is for. |
| [TimeInput](material3-timeinput.md) | material3 | Jetpack Compose | 80.2 | Both can appear only sometimes, and have a button that can be selected, show content and be pressed. | Only this one has text that can carry a label. Not found in either: what it is for. |
| [TimeInputImpl](material3-timeinputimpl.md) | material3 | Jetpack Compose | 67.0 | Both can appear only sometimes, and have a button that can be selected, show content and be pressed. | Only this one has text that can carry a label. Not found in either: what it is for. |
| [HorizontalPeriodToggle](material3-horizontalperiodtoggle.md) | material3 | Jetpack Compose | 70.9 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Only this one can appear only sometimes, and has text that can carry a label. Not found in either: what it is for. |
| [PeriodToggleImpl](material3-periodtoggleimpl.md) | material3 | Jetpack Compose | 71.4 | Both have a button that can be selected, show content and be pressed, and have text in a button. | Only this one can appear only sometimes, and has text that can carry a label. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
