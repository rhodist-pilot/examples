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
rhodist version: source-28849daf2d67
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

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._
- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: action (event), content (slot), image (slot), label (slot). _Effort: large._
- **Input count.** The component takes 17 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Code Quality

- **File size.** The component is 400 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
