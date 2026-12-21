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
rhodist version: source-42e1f44fabbe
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

- **Image names.** Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._
- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: size. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Token resolution safety.** 5 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Typography tokens.** Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (2 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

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
