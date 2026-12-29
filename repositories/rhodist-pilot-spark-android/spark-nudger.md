---
name: Nudger
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/stepper/Stepper.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 85.43
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - few todos
  - input defaults
  - locale aware formatting
  - simple functions
  - small files
  - tree shakability
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Nudger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Nudger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Nudger"]{1.0000, 1.0000, 0.9111, 0.7500, 0.8923, 0.3334, 0.8372, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Code Quality

- **File size.** The component is 736 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["SparkNudger"] --> c["Nudger"]
```

## Similarity

```mermaid
quadrantChart
    title Nudger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Nudger: [0.93, 0.50] radius: 8, color: #1a7f37
    NudgerForm: [0.54, 0.49]
    SparkNudger: [0.54, 0.42]
    ColorTrigger: [0.50, 0.13]
    SelectDemoCustomValue: [0.50, 0.07]
    ColorPicker: [0.47, 0.44]
    CalendarDay: [0.45, 0.11]
    CalendarNextButton: [0.45, 0.19]
    CalendarPrevButton: [0.45, 0.19]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NudgerForm](spark-nudgerform.md) | spark | Jetpack Compose | 84.7 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Not found in either: what it is for. |
| [SparkNudger](spark-sparknudger.md) | spark | Jetpack Compose | 80.6 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Not found in either: what it is for. |
| [ColorTrigger](../rhodist-pilot-ant-design/antd-colortrigger.md) | antd | React | 63.1 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only ColorTrigger has a button that can respond to keys. Not found in either: what it is for. |
| [SelectDemoCustomValue](../rhodist-pilot-bits-ui/docs-selectdemocustomvalue.md) | docs | Svelte | 59.5 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only SelectDemoCustomValue has a button that can respond to keys. Not found in either: what it is for. |
| [ColorPicker](../rhodist-pilot-ant-design/antd-colorpicker.md) | antd | React | 81.6 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only ColorPicker has a button that can respond to keys, and has room for content in text. Not found in either: what it is for. |
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 62.2 | Both can take focus, and have a button that can carry a label, be disabled and be pressed. | Only this one has text that can show content. Only CalendarDay has a button that can show content, and has room for content in a button. Not found in this one: what it is for. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both can take focus, and have a button that can carry a label, be disabled and be pressed. | Only this one has text that can show content. Only CalendarNextButton has a button that can show content, and has room for content in a button. Not found in this one: what it is for. |
| [CalendarPrevButton](../rhodist-pilot-bits-ui/bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both can take focus, and have a button that can carry a label, be disabled and be pressed. | Only this one has text that can show content. Only CalendarPrevButton has a button that can show content, and has room for content in a button. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
