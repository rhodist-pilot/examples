---
name: ClockDisplayNumbers
repository: compose/material3
source: commonMain/androidx/compose/material3/TimePicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 65.59
findings:
  - component description
  - composed content
  - element access
  - few runtime dependencies
  - few todos
  - import hygiene
  - input documentation
  - loading state handling
  - simple functions
  - small files
  - style overrides
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ClockDisplayNumbers

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ClockDisplayNumbers
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["ClockDisplayNumbers"]{1.0000, 0.7500, 0.0000, 0.4286, 0.5417, 1.0000, 0.5000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: state, colors. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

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
  p0["CompositionLocalProvider"] --> c["ClockDisplayNumbers"]
  p1["DisplaySeparator"] --> c
  p2["TimeSelector"] --> c
  c --> u0["HorizontalClockDisplay"]
  c --> u1["VerticalClockDisplay"]
```

**Components built on ClockDisplayNumbers**

- [HorizontalClockDisplay](material3-horizontalclockdisplay.md)
- [VerticalClockDisplay](material3-verticalclockdisplay.md)

## Similarity

```mermaid
quadrantChart
    title ClockDisplayNumbers
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ClockDisplayNumbers: [0.93, 0.50] radius: 8, color: #1a7f37
    TimeSelector: [0.42, 0.51]
    HorizontalClockDisplay: [0.37, 0.25]
    HorizontalTimePicker: [0.37, 0.65]
    VerticalClockDisplay: [0.37, 0.34]
    VerticalTimePicker: [0.37, 0.65]
    TimePicker: [0.36, 0.74]
    ComboboxInternalDismissButton: [0.27, 0.77]
    PriceTag: [0.26, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TimeSelector](material3-timeselector.md) | material3 | Jetpack Compose | 66.2 | Both can be selected and be pressed, and have text that can carry a label. | Not found in either: what it is for. |
| [HorizontalClockDisplay](material3-horizontalclockdisplay.md) | material3 | Jetpack Compose | 50.6 | Both can be selected and be pressed, and have text that can carry a label. | Only HorizontalClockDisplay can appear only sometimes, and has a button that can show content. Not found in either: what it is for. |
| [HorizontalTimePicker](material3-horizontaltimepicker.md) | material3 | Jetpack Compose | 74.7 | Both can be selected and be pressed, and have text that can carry a label. | Only HorizontalTimePicker can appear only sometimes, and has a button that can show content. Not found in either: what it is for. |
| [VerticalClockDisplay](material3-verticalclockdisplay.md) | material3 | Jetpack Compose | 56.1 | Both can be selected and be pressed, and have text that can carry a label. | Only VerticalClockDisplay can appear only sometimes, and has a button that can show content. Not found in either: what it is for. |
| [VerticalTimePicker](material3-verticaltimepicker.md) | material3 | Jetpack Compose | 74.7 | Both can be selected and be pressed, and have text that can carry a label. | Only VerticalTimePicker can appear only sometimes, and has a button that can show content. Not found in either: what it is for. |
| [TimePicker](material3-timepicker.md) | material3 | Jetpack Compose | 80.2 | Both can be selected and be pressed, and have text that can carry a label. | Only TimePicker can appear only sometimes, and has a button that can show content. Not found in either: what it is for. |
| [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both can be pressed, and have text that can carry a label. | Only this one can be selected. Only ComboboxInternalDismissButton has text that can take focus and show content. Not found in this one: what it is for. |
| [PriceTag](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both have text that can carry a label. | Only this one can be selected and be pressed. Only PriceTag can appear only sometimes, and has text that can show content. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
