---
name: FileUploadPreviewFileViewer
repository: rhodist-pilot/spark-ios
source: Modules/Components/FileUpload/Sources/Core/Components/Preview/View/Internal/FileUploadPreviewFileViewer.swift
framework: SwiftUI
written or installed: written
owner: none
score: 67.86
findings:
  - accessibility tests
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - input documentation
  - interaction tests
  - keyboard operability
  - semantic elements
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FileUploadPreviewFileViewer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FileUploadPreviewFileViewer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["FileUploadPreviewFileViewer"]{0.3333, 1.0000, 0.9000, 0.2857, 0.4154, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: fileDetails, filename, isPresented. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["FileUploadPreviewImageViewer"] --> c["FileUploadPreviewFileViewer"]
  p1["FileUploadPreviewPDFViewer"] --> c
  p2["FileUploadPreviewVideoViewer"] --> c
  p3["FileUploadPreviewWebViewer"] --> c
```

## Similarity

```mermaid
quadrantChart
    title FileUploadPreviewFileViewer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FileUploadPreviewFileViewer: [0.93, 0.50] radius: 8, color: #1a7f37
    CodeSyntaxView: [0.49, 0.59]
    BottomBarPortrait: [0.34, 0.64]
    ConditionalPortal: [0.30, 0.34]
    Page: [0.30, 0.03]
    ParentOutroTest: [0.30, 0.62]
    SparkButton: [0.30, 0.66]
    TooltipTriggerTeardownTest: [0.30, 0.59]
    AccordionMultiTestControlled: [0.30, 0.66]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CodeSyntaxView](sparkdemo-codesyntaxview.md) | SparkDemo | SwiftUI | 73.3 | Both are navigations. Both can be pressed and appear only sometimes, and have a navigation. | Only CodeSyntaxView has a scrolling area in a list, text in a scrolling area and a button in a list. |
| [BottomBarPortrait](../rhodist-pilot-spark-android/spark-bottombarportrait.md) | spark | Jetpack Compose | 76.5 | Both are navigations. Both can appear only sometimes, and have a navigation. | Only this one can be pressed. Only BottomBarPortrait can appear elsewhere on the page. |
| [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) | @repo/ssr-testing | React | 58.3 | Both can be pressed and appear only sometimes. | Only this one has a navigation. Only ConditionalPortal has a button and text. Not found in ConditionalPortal: what it is for. |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-portal-page-page.md) | @repo/ssr-testing | React | 39.3 | Both can be pressed and appear only sometimes. | Only this one has a navigation. Only Page has a heading, a button and text. Not found in Page: what it is for. |
| [ParentOutroTest](../rhodist-pilot-bits-ui/tests-parentoutrotest.md) | tests | Svelte | 75.3 | Both can be pressed and appear only sometimes. | This one is a navigation and ParentOutroTest is a button. |
| [SparkButton](sparkcomponentbutton-sparkbutton.md) | SparkComponentButton | SwiftUI | 77.5 | Both can be pressed and appear only sometimes. | Only this one has a navigation. Only SparkButton has a menu and a button. Not found in SparkButton: what it is for. |
| [TooltipTriggerTeardownTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerteardowntest.md) | tests | Svelte | 73.3 | Both can be pressed and appear only sometimes. | This one is a navigation and TooltipTriggerTeardownTest is a button. |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both can be pressed and appear only sometimes. | This one is a navigation and AccordionMultiTestControlled is a button. Only AccordionMultiTestControlled can show content. |
