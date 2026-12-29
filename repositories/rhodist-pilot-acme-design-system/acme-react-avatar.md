---
name: Avatar
repository: rhodist-pilot/acme-design-system
source: src/Avatar/Avatar.tsx
framework: React
written or installed: written
owner: none
score: 53.65
findings:
  - border tokens
  - component description
  - composed content
  - edge case coverage
  - element access
  - few hardcoded values
  - image name
  - input defaults
  - input documentation
  - state coverage
  - style overrides
  - test existence
  - text overflow handling
  - theme compatibility
  - token resolution safety
  - translatable text
  - typography tokens
  - usage examples
  - usage guidance
  - validated urls
very similar components: none
component version: 2.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Avatar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Avatar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Avatar"]{0.0000, 0.6799, 0.7000, 0.2619, 0.0000, 1.0000, 1.0000, 1.0000, 0.0833, 1.0000, 0.3750, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Accessibility

- **Image names.** Some images have no name for screen readers to announce. Describe every meaningful image in text, and mark decorative ones as decorative. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: size. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Token fallbacks.** The styles have 5 design token references with no fallback, so a renamed or removed token could show the wrong style. Add a fallback value for each one, or use references the build checks. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Hardcoded values.** The styles contain 2 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Avatar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Avatar · acme/react: [0.93, 0.50] radius: 8, color: #1a7f37
    Avatar · naive-ui: [0.53, 0.62]
    RatingStarsUIStackView: [0.49, 0.83]
    Avatar · antd: [0.49, 0.93]
    ButtonUIImageView: [0.43, 0.92]
    IconUIView: [0.43, 0.77]
    RatingStarUIView: [0.43, 0.97]
    SparkUIIcon: [0.43, 0.97]
    UIControlStateImageView: [0.43, 0.90]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Avatar · naive-ui](../rhodist-pilot-naive-ui/naive-ui-avatar.md) | naive-ui | Vue | 60.6 | Both are text. Both can appear only sometimes, have an image that can show an image or media, have text that can show content, and have an image in text. | Only Avatar · naive-ui has an image that can load something, and has room for content in text. |
| [RatingStarsUIStackView](../rhodist-pilot-spark-ios/spark-ratingstarsuistackview.md) | Spark | UIKit | 73.2 | Both can appear only sometimes, and have an image that can show an image or media. | Only this one has text that can show content. Not found in RatingStarsUIStackView: what it is for and what it is made of. |
| [Avatar · antd](../rhodist-pilot-ant-design/antd-avatar.md) | antd | React | 79.5 | Both are text. Both can appear only sometimes, have an image that can show an image or media, have text that can show content, and have an image in text. | Only Avatar · antd has an image that can load something and carry a label. |
| [ButtonUIImageView](../rhodist-pilot-spark-ios/spark-buttonuiimageview.md) | Spark | UIKit | 78.9 | Both have an image that can show an image or media. | Only this one can appear only sometimes, and has text that can show content. Not found in ButtonUIImageView: what it is for and what it is made of. |
| [IconUIView](../rhodist-pilot-spark-ios/spark-iconuiview.md) | Spark | UIKit | 69.8 | Both have an image that can show an image or media. | Only this one can appear only sometimes, and has text that can show content. Not found in IconUIView: what it is for and what it is made of. |
| [RatingStarUIView](../rhodist-pilot-spark-ios/spark-ratingstaruiview.md) | Spark | UIKit | 84.7 | Both have an image that can show an image or media. | Only this one can appear only sometimes, and has text that can show content. Not found in RatingStarUIView: what it is for and what it is made of. |
| [SparkUIIcon](../rhodist-pilot-spark-ios/spark-sparkuiicon.md) | Spark | UIKit | 85.2 | Both have an image that can show an image or media. | Only this one can appear only sometimes, and has text that can show content. Not found in SparkUIIcon: what it is for and what it is made of. |
| [UIControlStateImageView](../rhodist-pilot-spark-ios/spark-uicontrolstateimageview.md) | Spark | UIKit | 77.4 | Both have an image that can show an image or media. | Only this one can appear only sometimes, and has text that can show content. Not found in UIControlStateImageView: what it is for and what it is made of. |
