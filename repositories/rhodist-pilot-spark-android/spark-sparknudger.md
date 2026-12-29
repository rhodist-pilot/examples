---
name: SparkNudger
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/SparkNudger.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 80.63
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - locale aware formatting
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkNudger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkNudger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkNudger"]{1.0000, 1.0000, 0.9000, 0.3750, 0.8923, 0.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, onValueChange, modifier, range, suffix, placeholder, step, enabled, flexible, interactionSource, testTag, allowSemantics. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["MiddleText"] --> c["SparkNudger"]
  p1["RepeatableIconButton"] --> c
  c --> u0["Nudger"]
  c --> u1["NudgerForm"]
```

**Components built on SparkNudger**

- [Nudger](spark-nudger.md)
- [NudgerForm](spark-nudgerform.md)

## Similarity

```mermaid
quadrantChart
    title SparkNudger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkNudger: [0.93, 0.50] radius: 8, color: #1a7f37
    Nudger: [0.54, 0.58]
    NudgerForm: [0.54, 0.57]
    ColorTrigger: [0.50, 0.21]
    SelectDemoCustomValue: [0.50, 0.15]
    ColorPicker: [0.47, 0.52]
    CalendarDay: [0.45, 0.19]
    CalendarNextButton: [0.45, 0.27]
    CalendarPrevButton: [0.45, 0.27]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Nudger](spark-nudger.md) | spark | Jetpack Compose | 85.4 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Not found in either: what it is for. |
| [NudgerForm](spark-nudgerform.md) | spark | Jetpack Compose | 84.7 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Not found in either: what it is for. |
| [ColorTrigger](../rhodist-pilot-ant-design/antd-colortrigger.md) | antd | React | 63.1 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only ColorTrigger has a button that can respond to keys. Not found in either: what it is for. |
| [SelectDemoCustomValue](../rhodist-pilot-bits-ui/docs-selectdemocustomvalue.md) | docs | Svelte | 59.5 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only SelectDemoCustomValue has a button that can respond to keys. Not found in either: what it is for. |
| [ColorPicker](../rhodist-pilot-ant-design/antd-colorpicker.md) | antd | React | 81.6 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only ColorPicker has a button that can respond to keys, and has room for content in text. Not found in either: what it is for. |
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 62.2 | Both can take focus, and have a button that can carry a label, be disabled and be pressed. | Only this one has text that can show content. Only CalendarDay has a button that can show content, and has room for content in a button. Not found in this one: what it is for. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both can take focus, and have a button that can carry a label, be disabled and be pressed. | Only this one has text that can show content. Only CalendarNextButton has a button that can show content, and has room for content in a button. Not found in this one: what it is for. |
| [CalendarPrevButton](../rhodist-pilot-bits-ui/bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both can take focus, and have a button that can carry a label, be disabled and be pressed. | Only this one has text that can show content. Only CalendarPrevButton has a button that can show content, and has room for content in a button. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
