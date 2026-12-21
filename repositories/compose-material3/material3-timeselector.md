---
name: TimeSelector
repository: compose/material3
source: commonMain/androidx/compose/material3/TimePicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 66.15
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - few runtime dependencies
  - few todos
  - import hygiene
  - input documentation
  - loading state handling
  - locale aware formatting
  - semantic elements
  - simple functions
  - small files
  - text overflow handling
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TimeSelector

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TimeSelector
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TimeSelector"]{0.8333, 1.0000, 0.8000, 0.0000, 0.4286, 0.5417, 1.0000, 0.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, value, state, selection, colors. _Effort: small._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._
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

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["TimeSelector"] --> u0["ClockDisplayNumbers"]
```

**Components built on TimeSelector**

- [ClockDisplayNumbers](material3-clockdisplaynumbers.md)

## Similarity

```mermaid
quadrantChart
    title TimeSelector
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TimeSelector: [0.93, 0.50] radius: 8, color: #1a7f37
    ClockDisplayNumbers: [0.42, 0.49]
    HorizontalClockDisplay: [0.35, 0.24]
    HorizontalTimePicker: [0.35, 0.64]
    VerticalClockDisplay: [0.35, 0.33]
    VerticalTimePicker: [0.35, 0.64]
    TimePicker: [0.34, 0.73]
    CatalogTab: [0.29, 0.43]
    ComboboxInternalDismissButton: [0.25, 0.76]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ClockDisplayNumbers](material3-clockdisplaynumbers.md) | material3 | Jetpack Compose | 65.6 | Both can be selected and be pressed, and have text that can carry a label. | Not found in either: what it is for. |
| [HorizontalClockDisplay](material3-horizontalclockdisplay.md) | material3 | Jetpack Compose | 50.6 | Both can be selected and be pressed, and have text that can carry a label. | Only HorizontalClockDisplay can appear only sometimes, and has a button that can show content. Not found in either: what it is for. |
| [HorizontalTimePicker](material3-horizontaltimepicker.md) | material3 | Jetpack Compose | 74.7 | Both can be selected and be pressed, and have text that can carry a label. | Only HorizontalTimePicker can appear only sometimes, and has a button that can show content. Not found in either: what it is for. |
| [VerticalClockDisplay](material3-verticalclockdisplay.md) | material3 | Jetpack Compose | 56.1 | Both can be selected and be pressed, and have text that can carry a label. | Only VerticalClockDisplay can appear only sometimes, and has a button that can show content. Not found in either: what it is for. |
| [VerticalTimePicker](material3-verticaltimepicker.md) | material3 | Jetpack Compose | 74.7 | Both can be selected and be pressed, and have text that can carry a label. | Only VerticalTimePicker can appear only sometimes, and has a button that can show content. Not found in either: what it is for. |
| [TimePicker](material3-timepicker.md) | material3 | Jetpack Compose | 80.2 | Both can be selected and be pressed, and have text that can carry a label. | Only TimePicker can appear only sometimes, and has a button that can show content. Not found in either: what it is for. |
| [CatalogTab](../rhodist-pilot-spark-android/spark-catalog-catalogtab.md) | spark-catalog | Jetpack Compose | 61.8 | Both can be selected and be pressed, and have text. | Only this one has text that can carry a label. Not found in this one: what it is for. |
| [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both can be pressed, and have text that can carry a label. | Only this one can be selected. Only ComboboxInternalDismissButton has text that can take focus and show content. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
