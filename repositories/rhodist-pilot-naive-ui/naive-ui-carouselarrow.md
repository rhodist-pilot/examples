---
name: CarouselArrow
repository: rhodist-pilot/naive-ui
source: src/carousel/src/CarouselArrow.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 66.32
findings:
  - button name
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - keyboard operability
  - semantic elements
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# CarouselArrow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CarouselArrow
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["CarouselArrow"]{0.4737, 1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._
- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["CarouselArrow"] --> u0["Carousel"]
```

**Components built on CarouselArrow**

- [Carousel](naive-ui-carousel.md)

## Similarity

```mermaid
quadrantChart
    title CarouselArrow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CarouselArrow: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonMainUIView: [0.40, 0.76]
    NzTextCopy: [0.40, 0.56]
    ProgressTrackerAccessibilityUIControl: [0.40, 0.65]
    SparkUICard: [0.40, 0.71]
    TouchOutsideStopPropagationTest: [0.40, 0.62]
    CollapsibleReplacementTest: [0.39, 0.56]
    CheckboxUIView: [0.39, 0.68]
    ClearButton: [0.39, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonMainUIView](../rhodist-pilot-spark-ios/spark-buttonmainuiview.md) | Spark | UIKit | 81.7 | Both have a button that can be pressed. | Only this one has an icon that can draw a picture, and has an icon in a button. Not found in this one: what it is for. |
| [NzTextCopy](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztextcopy.md) | ng-zorro-antd | Angular | 69.7 | Both have a button that can be pressed. | Only this one has an icon that can draw a picture, and has an icon in a button. Not found in this one: what it is for. |
| [ProgressTrackerAccessibilityUIControl](../rhodist-pilot-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) | Spark | UIKit | 75.4 | Both have a button that can be pressed. | Only this one has an icon that can draw a picture, and has an icon in a button. Not found in this one: what it is for. |
| [SparkUICard](../rhodist-pilot-spark-ios/spark-sparkuicard.md) | Spark | UIKit | 78.7 | Both have a button that can be pressed. | Only this one has an icon that can draw a picture, and has an icon in a button. Not found in this one: what it is for. |
| [TouchOutsideStopPropagationTest](../rhodist-pilot-bits-ui/tests-touchoutsidestoppropagationtest.md) | tests | Svelte | 73.6 | Both have a button that can be pressed. | Only this one has an icon that can draw a picture, and has an icon in a button. Not found in this one: what it is for. |
| [CollapsibleReplacementTest](../rhodist-pilot-bits-ui/tests-collapsiblereplacementtest.md) | tests | Svelte | 69.9 | Both have a button that can be pressed. | Only this one has an icon that can draw a picture, and has an icon in a button. Only CollapsibleReplacementTest can show content. Not found in this one: what it is for. |
| [CheckboxUIView](../rhodist-pilot-spark-ios/spark-checkboxuiview.md) | Spark | UIKit | 77.0 | Both have a button that can be pressed. | Only this one has an icon that can draw a picture, and has an icon in a button. Only CheckboxUIView has text in a button. Not found in this one: what it is for. |
| [ClearButton](../rhodist-pilot-spark-ios/sparkcomponentformfield-clearbutton.md) | SparkComponentFormField | SwiftUI | 77.7 | Both have a button that can be pressed. | Only this one has an icon that can draw a picture, and has an icon in a button. Only ClearButton has text in a button. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
