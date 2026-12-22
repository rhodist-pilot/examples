---
name: SparkUIXXX
repository: rhodist-pilot/spark-ios
source: .claude/skills/spark-component-snapshots-testing/template/code/SparkUIXXX.swift
framework: UIKit
written or installed: written
owner: none
score: 88.28
findings:
  - edge case coverage
  - error containment
  - few todos
  - input defaults
  - interaction tests
  - loading state handling
  - null tolerance
  - small files
  - text overflow handling
  - usage examples
very similar components:
  - SparkUITab
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SparkUIXXX

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkUIXXX
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUIXXX"]{1.0000, 1.0000, 0.9583, 0.7857, 0.7077, 1.0000, 0.8842, 1.0000, 0.6000, 0.3750, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 4 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 477 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SparkUIXXX
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkUIXXX: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUITab: [0.89, 0.50]
    IconButton: [0.57, 0.06]
    RepeatableIconButton: [0.51, 0.29]
    CalendarDay: [0.49, 0.07]
    CalendarNextButton: [0.49, 0.14]
    CalendarPrevButton: [0.49, 0.14]
    WaCopyButton: [0.48, 0.20]
    TextLinkUIView: [0.47, 0.33]
```

The most similar is SparkUITab. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkUITab](spark-sparkuitab.md) | Spark | UIKit | 88.4 | Both are buttons. Both have a button that can show an image or media, carry a label, be disabled and show content. | — |
| [IconButton](../rhodist-pilot-acme-design-system/acme-react-iconbutton.md) | @acme/react | React | 62.0 | Both are buttons. Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one can be hidden, has a button that can show an image or media, and has a scrolling area in a button. |
| [RepeatableIconButton](../rhodist-pilot-spark-android/spark-repeatableiconbutton.md) | spark | Jetpack Compose | 75.8 | Both are buttons. Both have a button that can carry a label, be disabled and be pressed. | Only this one can be hidden, and has a button that can show an image or media and show content. |
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 62.2 | Both are buttons. Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one can be hidden, has a button that can show an image or media, and has a scrolling area in a button. Only CalendarDay can appear only sometimes, has a button that can take focus, and has room for content in a button. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one can be hidden, has a button that can show an image or media, and has a scrolling area in a button. Only CalendarNextButton can appear only sometimes, has a button that can take focus, and has room for content in a button. |
| [CalendarPrevButton](../rhodist-pilot-bits-ui/bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one can be hidden, has a button that can show an image or media, and has a scrolling area in a button. Only CalendarPrevButton can appear only sometimes, has a button that can take focus, and has room for content in a button. |
| [WaCopyButton](../rhodist-pilot-webawesome/awesome-me-webawesome-wacopybutton.md) | @awesome.me/webawesome | Lit | 70.5 | Both are buttons. Both can be hidden, and have a button that can carry a label, be disabled and show content. | Only this one has a button that can show an image or media, and has a scrolling area in a button. Only WaCopyButton can appear only sometimes, has a button that can be hidden, and has room for content in a button. |
| [TextLinkUIView](spark-textlinkuiview.md) | Spark | UIKit | 78.1 | Both are buttons. Both can be hidden, and have a button that can show an image or media and be pressed. | Only this one has a button that can carry a label, be disabled and show content. Only TextLinkUIView has an image that can show an image or media, and has text in a button. |
