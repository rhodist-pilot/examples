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
rhodist version: source-253f0ffe9790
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Documentation

- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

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
