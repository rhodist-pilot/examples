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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: state, colors. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 2020 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 16. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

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

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
