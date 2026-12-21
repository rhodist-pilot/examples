---
name: Banner
repository: rhodist-pilot/known-components
source: feature-markdown-outliers/src/Banner/Banner.tsx
framework: React
written or installed: written
owner: none
score: 84.32
findings:
  - edge case coverage
  - element access
  - interaction tests
  - labels from page
  - null tolerance
  - semantic elements
  - style overrides
  - translatable text
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Banner

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Banner
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Banner"]{0.8393, 1.0000, 0.8571, 0.9375, 0.5385, 1.0000, 1.0000, 1.0000, 0.6667, 0.6000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Documentation

- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Banner
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Banner: [0.93, 0.50] radius: 8, color: #1a7f37
    OneSlidePerMove: [0.42, 0.16]
    TwoSlidesPerPage: [0.42, 0.16]
    A11yChip: [0.40, 0.03]
    A11yPopover: [0.38, 0.09]
    A11yIconButton: [0.36, 0.14]
    Chip: [0.36, 0.56]
    Tag: [0.36, 0.37]
    A11yButton: [0.35, 0.09]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [OneSlidePerMove](../rhodist-pilot-spark-web/spark-oneslidepermove.md) | spark | React | 64.0 | Both are regions. Both can show that it is busy, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has a region that can show that it is busy, and has room for content in text. Only OneSlidePerMove has a region that can show content, and has a button that can announce changes and show that it is busy. |
| [TwoSlidesPerPage](../rhodist-pilot-spark-web/spark-twoslidesperpage.md) | spark | React | 64.0 | Both are regions. Both can show that it is busy, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has a region that can show that it is busy, and has room for content in text. Only TwoSlidesPerPage has a region that can show content, and has a button that can announce changes and show that it is busy. |
| [A11yChip](../rhodist-pilot-spark-web/spark-a11ychip.md) | spark | React | 52.9 | Both are regions. Both can be pressed, have a button that can carry a label, have text that can show content, and have text in a region. | Only this one has a region that can show that it is busy, has a button that can be pressed, and has a button in a region. Only A11yChip has a button that can take focus and be disabled, and has text that can be pressed. |
| [A11yPopover](../rhodist-pilot-spark-web/spark-a11ypopover.md) | spark | React | 59.7 | Both are regions. Both can show that it is busy and carry a label, have a button that can be pressed, and have text that can show content. | Only this one has a region that can show that it is busy, and has room for content in text. Only A11yPopover has a region that can show content, and has a button that can announce changes and show that it is busy. |
| [A11yIconButton](../rhodist-pilot-spark-web/spark-a11yiconbutton.md) | spark | React | 62.5 | Both are regions. Both can show that it is busy, have a button that can be pressed, have text that can show content, and have a button in a region. | Only this one has a region that can show that it is busy, has a button that can carry a label, and has room for content in text. Only A11yIconButton has a button that can announce changes, show that it is busy and be disabled. |
| [Chip](fixture-feature-vue-indirection-chip.md) | @fixture/feature-vue-indirection | Vue | 88.2 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | This one is a region and Chip is text. Only this one has a region that can show that it is busy, and has a button in a region and text in a region. Only Chip has a button in text. |
| [Tag](fixture-feature-unshipped-demo-tag.md) | @fixture/feature-unshipped-demo | React | 76.5 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | This one is a region and Tag is text. Only this one has a region that can show that it is busy, and has a button in a region and text in a region. Only Tag has a button in text. |
| [A11yButton](../rhodist-pilot-spark-web/spark-a11ybutton.md) | spark | React | 59.7 | Both are regions. Both can show that it is busy, have a button that can be pressed, have text that can show content, and have a button in a region. | Only this one has a region that can show that it is busy, has a button that can carry a label, and has text in a region. Only A11yButton has a button that can announce changes, show that it is busy and be disabled. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
