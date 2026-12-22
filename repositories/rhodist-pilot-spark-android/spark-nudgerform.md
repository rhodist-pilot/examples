---
name: NudgerForm
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/stepper/Stepper.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 84.73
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
rhodist version: source-28849daf2d67
---

# NudgerForm

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NudgerForm
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NudgerForm"]{1.0000, 1.0000, 0.8409, 0.7500, 0.8923, 0.3334, 0.8372, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Code Quality

- **File size.** The component is 736 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 15 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkNudger"] --> c["NudgerForm"]
  p1["StepperFormScaffold"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NudgerForm
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NudgerForm: [0.93, 0.50] radius: 8, color: #1a7f37
    Nudger: [0.54, 0.51]
    SparkNudger: [0.54, 0.43]
    ColorTrigger: [0.51, 0.14]
    SelectDemoCustomValue: [0.51, 0.08]
    ColorPicker: [0.49, 0.45]
    CopyBtn: [0.46, 0.22]
    CalendarDay: [0.44, 0.12]
    CalendarNextButton: [0.44, 0.20]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Nudger](spark-nudger.md) | spark | Jetpack Compose | 85.4 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Not found in either: what it is for. |
| [SparkNudger](spark-sparknudger.md) | spark | Jetpack Compose | 80.6 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Not found in either: what it is for. |
| [ColorTrigger](../rhodist-pilot-ant-design/antd-colortrigger.md) | antd | React | 63.1 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only ColorTrigger has a button that can respond to keys. Not found in either: what it is for. |
| [SelectDemoCustomValue](../rhodist-pilot-bits-ui/docs-selectdemocustomvalue.md) | docs | Svelte | 59.5 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only SelectDemoCustomValue has a button that can respond to keys. Not found in either: what it is for. |
| [ColorPicker](../rhodist-pilot-ant-design/antd-colorpicker.md) | antd | React | 81.6 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only ColorPicker has a button that can respond to keys, and has room for content in text. Not found in either: what it is for. |
| [CopyBtn](../rhodist-pilot-ant-design/antd-copybtn.md) | antd | React | 68.1 | Both can take focus, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has a button that can be disabled. Only CopyBtn has room for content in text. Not found in this one: what it is for. |
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 62.2 | Both can take focus, and have a button that can carry a label, be disabled and be pressed. | Only this one has text that can show content. Only CalendarDay has a button that can show content, and has room for content in a button. Not found in this one: what it is for. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both can take focus, and have a button that can carry a label, be disabled and be pressed. | Only this one has text that can show content. Only CalendarNextButton has a button that can show content, and has room for content in a button. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
