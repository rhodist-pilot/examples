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
rhodist version: source-253f0ffe9790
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

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Code Quality

- **Unfinished work.** The code contains 4 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 477 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
    CalendarDay: [0.49, 0.11]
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
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 64.8 | Both are buttons. Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one can be hidden, has a button that can show an image or media, and has a scrolling area in a button. Only CalendarDay can appear only sometimes, has a button that can take focus, and has room for content in a button. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one can be hidden, has a button that can show an image or media, and has a scrolling area in a button. Only CalendarNextButton can appear only sometimes, has a button that can take focus, and has room for content in a button. |
| [CalendarPrevButton](../rhodist-pilot-bits-ui/bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one can be hidden, has a button that can show an image or media, and has a scrolling area in a button. Only CalendarPrevButton can appear only sometimes, has a button that can take focus, and has room for content in a button. |
| [WaCopyButton](../rhodist-pilot-webawesome/awesome-me-webawesome-wacopybutton.md) | @awesome.me/webawesome | Lit | 70.5 | Both are buttons. Both can be hidden, and have a button that can carry a label, be disabled and show content. | Only this one has a button that can show an image or media, and has a scrolling area in a button. Only WaCopyButton can appear only sometimes, has a button that can be hidden, and has room for content in a button. |
| [TextLinkUIView](spark-textlinkuiview.md) | Spark | UIKit | 78.1 | Both are buttons. Both can be hidden, and have a button that can show an image or media and be pressed. | Only this one has a button that can carry a label, be disabled and show content. Only TextLinkUIView has an image that can show an image or media, and has text in a button. |
