---
name: SparkButton
repository: rhodist-pilot/spark-ios
source: Modules/Components/Button/Sources/Core/View/SwiftUI/SparkButton.swift
framework: SwiftUI
written or installed: written
owner: none
score: 77.51
findings:
  - accessibility tests
  - button name
  - controlled uncontrolled support
  - edge case coverage
  - error containment
  - few inputs
  - focus management
  - input defaults
  - input naming
  - interaction tests
  - loading state handling
  - null tolerance
  - small files
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkButton"]{0.6000, 1.0000, 0.6337, 0.8750, 0.4154, 1.0000, 0.9722, 1.0000, 0.3125, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._
- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: action (event), content (slot), image (slot), label (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 17 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Code Quality

- **File size.** The component is 400 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkButton"] --> u0["SparkFileUploadButton"]
```

**Components built on SparkButton**

- [SparkFileUploadButton](sparkcomponentfileupload-sparkfileuploadbutton.md)

## Similarity

```mermaid
quadrantChart
    title SparkButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkButton: [0.93, 0.50] radius: 8, color: #1a7f37
    ParentOutroTest: [0.54, 0.46]
    TooltipTriggerTeardownTest: [0.54, 0.43]
    AccordionMultiTestControlled: [0.53, 0.50]
    AccordionSingleTestControlled: [0.53, 0.46]
    ConditionalPortal: [0.53, 0.18]
    Page: [0.52, 0.03]
    CodeSyntaxView: [0.49, 0.43]
    CalendarTest: [0.49, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ParentOutroTest](../rhodist-pilot-bits-ui/tests-parentoutrotest.md) | tests | Svelte | 75.3 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has a menu. Not found in this one: what it is for. |
| [TooltipTriggerTeardownTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerteardowntest.md) | tests | Svelte | 73.3 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has a menu. Not found in this one: what it is for. |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has a menu. Only AccordionMultiTestControlled can show content. Not found in this one: what it is for. |
| [AccordionSingleTestControlled](../rhodist-pilot-bits-ui/tests-accordionsingletestcontrolled.md) | tests | Svelte | 75.2 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has a menu. Only AccordionSingleTestControlled can show content. Not found in this one: what it is for. |
| [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) | @repo/ssr-testing | React | 58.3 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has a menu. Only ConditionalPortal has text. Not found in either: what it is for. |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-portal-page-page.md) | @repo/ssr-testing | React | 39.3 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has a menu. Only Page has a heading and text. Not found in either: what it is for. |
| [CodeSyntaxView](sparkdemo-codesyntaxview.md) | SparkDemo | SwiftUI | 73.3 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has a menu and a button. Only CodeSyntaxView has a scrolling area in a list, text in a scrolling area and a scrolling area in a navigation. Not found in this one: what it is for. |
| [CalendarTest](../rhodist-pilot-bits-ui/tests-calendartest.md) | tests | Svelte | 71.6 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has a menu and a button. Only CalendarTest can show content, and has a button in a main and a main. Not found in this one: what it is for. |
