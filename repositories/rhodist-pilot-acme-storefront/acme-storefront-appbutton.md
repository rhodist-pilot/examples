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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: variant, disabled, loading, onClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default, loading. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Hardcoded values.** The styles contain 13 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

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
