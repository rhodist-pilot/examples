---
name: AppButton
repository: rhodist-pilot/acme-storefront
source: src/components/AppButton.vue
framework: Vue
written or installed: written
owner: none
score: 65.37
findings:
  - accessibility tests
  - border tokens
  - changelog
  - color tokens
  - component description
  - edge case coverage
  - few hardcoded values
  - input documentation
  - interaction tests
  - spacing tokens
  - state coverage
  - text overflow handling
  - theme compatibility
  - typography tokens
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - ChipDashed
  - FilledIconButton
  - IconButton
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# AppButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AppButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["AppButton"]{1.0000, 0.0600, 1.0000, 0.0000, 0.3077, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: variant, disabled, loading, onClick. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default, loading. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Typography tokens.** Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (13 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["AppButton"] --> u0["ProductCard"]
```

**Components built on AppButton**

- [ProductCard](acme-storefront-productcard.md)

## Similarity

```mermaid
quadrantChart
    title AppButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AppButton: [0.93, 0.50] radius: 8, color: #1a7f37
    ChipDashed: [0.77, 0.90]
    FilledIconButton: [0.77, 0.86]
    IconButton: [0.77, 0.86]
    NzButton: [0.71, 0.72]
    ButtonView: [0.65, 0.51]
    IconButtonView: [0.64, 0.55]
    PaginationNextButton: [0.62, 0.53]
    PaginationPrevButton: [0.62, 0.53]
```

The most similar is ChipDashed. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ChipDashed](../rhodist-pilot-spark-android/spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both are buttons. Both have a button that can be disabled, show content and be pressed, and have room for content in a button. | Only this one can appear only sometimes, and has text in a button. |
| [FilledIconButton](../rhodist-pilot-spark-android/spark-fillediconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled, show content and be pressed, and have room for content in a button. | Only this one can appear only sometimes, and has text in a button. |
| [IconButton](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled, show content and be pressed, and have room for content in a button. | Only this one can appear only sometimes, and has text in a button. |
| [NzButton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbutton.md) | ng-zorro-antd | Angular | 78.8 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled, show content and be pressed. | Only NzButton has a button that can take focus. |
| [ButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonview.md) | SparkComponentButton | SwiftUI | 65.7 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one has a button that can show content, and has text in a button and room for content in a button. Only ButtonView has text and room for content. |
| [IconButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-iconbuttonview.md) | SparkComponentButton | SwiftUI | 68.5 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one has a button that can show content, and has text in a button and room for content in a button. Only IconButtonView has room for content. |
| [PaginationNextButton](../rhodist-pilot-bits-ui/bits-ui-paginationnextbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled, show content and be pressed. | Only this one has text in a button. Only PaginationNextButton has a button that can respond to keys, and has room for content. |
| [PaginationPrevButton](../rhodist-pilot-bits-ui/bits-ui-paginationprevbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled, show content and be pressed. | Only this one has text in a button. Only PaginationPrevButton has a button that can respond to keys, and has room for content. |
