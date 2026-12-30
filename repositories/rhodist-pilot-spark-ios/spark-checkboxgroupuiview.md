---
name: CheckboxGroupUIView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Checkbox/Sources/Core/View/UIKit/CheckboxGroupUIView.swift
framework: UIKit
written or installed: written
owner: none
score: 79.63
findings:
  - button name
  - component description
  - edge case coverage
  - input defaults
  - input documentation
  - interaction tests
  - null tolerance
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CheckboxGroupUIView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CheckboxGroupUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["CheckboxGroupUIView"]{0.7500, 1.0000, 0.8000, 0.5000, 0.6154, 1.0000, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: theme, alignment. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title CheckboxGroupUIView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CheckboxGroupUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonNestedSlottable · repo/ssr-testing: [0.74, 0.08]
    ButtonNestedSlottable · repo/ssr-testing: [0.74, 0.08]
    TooltipTriggerDetachTest: [0.66, 0.40]
    TooltipDemoControlledTriggerId: [0.58, 0.21]
    IconButtonNestedSlottable: [0.57, 0.03]
    Banner: [0.56, 0.23]
    ButtonSlottable · repo/ssr-testing: [0.55, 0.16]
    ButtonSlottable · repo/ssr-testing: [0.55, 0.16]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both are buttons. Both have a button that can be pressed, have text that can show content, and have text in a button. | Only this one has a scrolling area in a button. |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both are buttons. Both have a button that can be pressed, have text that can show content, and have text in a button. | Only this one has a scrolling area in a button. |
| [TooltipTriggerDetachTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerdetachtest.md) | tests | Svelte | 73.3 | Both are buttons. Both have a button that can be pressed, and have text that can show content. | Only this one has a scrolling area in a button and text in a button. Only TooltipTriggerDetachTest can appear only sometimes, and has text. |
| [TooltipDemoControlledTriggerId](../rhodist-pilot-bits-ui/docs-tooltipdemocontrolledtriggerid.md) | docs | Svelte | 62.2 | Both have a button that can be pressed, have text that can show content, and have text in a button. | Only this one has a scrolling area in a button. Only TooltipDemoControlledTriggerId has text. Not found in TooltipDemoControlledTriggerId: what it is for. |
| [IconButtonNestedSlottable](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-iconbuttonnestedslottable.md) | @repo/ssr-testing | React | 38.8 | Both are buttons. Both have a button that can be pressed, and have text that can show content. | Only this one has a scrolling area in a button and text in a button. Only IconButtonNestedSlottable has a button that can show content, and has text. |
| [Banner](../rhodist-pilot-known-components/acmebanner-banner.md) | AcmeBanner | SwiftUI | 63.1 | Both have a button that can be pressed, and have text that can show content. | Only this one has a scrolling area in a button and text in a button. Only Banner has text. Not found in Banner: what it is for. |
| [ButtonSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonslottable.md) | @repo/ssr-testing | React | 58.9 | Both are buttons. Both can show content, have a button that can be pressed, and have text in a button. | Only this one has text that can show content, and has a scrolling area in a button. Only ButtonSlottable · @repo/ssr-testing has room for content in a button. |
| [ButtonSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonslottable.md) | @repo/ssr-testing | React | 58.9 | Both are buttons. Both can show content, have a button that can be pressed, and have text in a button. | Only this one has text that can show content, and has a scrolling area in a button. Only ButtonSlottable · @repo/ssr-testing has room for content in a button. |
