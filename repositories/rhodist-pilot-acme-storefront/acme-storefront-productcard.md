---
name: ProductCard
repository: rhodist-pilot/acme-storefront
source: src/components/ProductCard.vue
framework: Vue
written or installed: written
owner: none
score: 65.6
findings:
  - accessibility tests
  - border tokens
  - changelog
  - color tokens
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - input defaults
  - interaction tests
  - null tolerance
  - spacing tokens
  - state coverage
  - text overflow handling
  - theme compatibility
  - translatable text
  - typography tokens
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ProductCard

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ProductCard
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ProductCard"]{1.0000, 0.0850, 0.9167, 0.2857, 0.3077, 1.0000, 1.0000, 1.0000, 0.3333, 0.6667, 0.7500, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Design Token Compliance

- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Typography tokens.** Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (8 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AppButton"] --> c["ProductCard"]
  p1["PriceTag"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ProductCard
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ProductCard: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkButtonAi: [0.53, 0.87]
    SparkButtonBoost: [0.53, 0.85]
    SparkButtonContrast: [0.53, 0.92]
    SparkButtonDanger: [0.53, 0.79]
    SparkButtonGhost: [0.53, 0.92]
    SparkButtonPrimary: [0.53, 0.90]
    SparkButtonSecondary: [0.53, 0.90]
    SparkButtonSuccess: [0.53, 0.79]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkButtonAi](../rhodist-pilot-spark-android/spark-sparkbuttonai.md) | spark | Jetpack Compose | 87.9 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | This one is an article and SparkButtonAi is a button. Only this one has a button in an article, a heading in an article and an image in an article. Only SparkButtonAi has a progress bar in a button and an image in a button. |
| [SparkButtonBoost](../rhodist-pilot-spark-android/spark-sparkbuttonboost.md) | spark | Jetpack Compose | 86.4 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | This one is an article and SparkButtonBoost is a button. Only this one has a button in an article, a heading in an article and an image in an article. Only SparkButtonBoost has a progress bar in a button and an image in a button. |
| [SparkButtonContrast](../rhodist-pilot-spark-android/spark-sparkbuttoncontrast.md) | spark | Jetpack Compose | 90.9 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | This one is an article and SparkButtonContrast is a button. Only this one has a button in an article, a heading in an article and an image in an article. Only SparkButtonContrast has a progress bar in a button and an image in a button. |
| [SparkButtonDanger](../rhodist-pilot-spark-android/spark-sparkbuttondanger.md) | spark | Jetpack Compose | 83.3 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | This one is an article and SparkButtonDanger is a button. Only this one has a button in an article, a heading in an article and an image in an article. Only SparkButtonDanger has a progress bar in a button and an image in a button. |
| [SparkButtonGhost](../rhodist-pilot-spark-android/spark-sparkbuttonghost.md) | spark | Jetpack Compose | 90.9 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | This one is an article and SparkButtonGhost is a button. Only this one has a button in an article, a heading in an article and an image in an article. Only SparkButtonGhost has a progress bar in a button and an image in a button. |
| [SparkButtonPrimary](../rhodist-pilot-spark-android/spark-sparkbuttonprimary.md) | spark | Jetpack Compose | 89.7 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | This one is an article and SparkButtonPrimary is a button. Only this one has a button in an article, a heading in an article and an image in an article. Only SparkButtonPrimary has a progress bar in a button and an image in a button. |
| [SparkButtonSecondary](../rhodist-pilot-spark-android/spark-sparkbuttonsecondary.md) | spark | Jetpack Compose | 89.7 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | This one is an article and SparkButtonSecondary is a button. Only this one has a button in an article, a heading in an article and an image in an article. Only SparkButtonSecondary has a progress bar in a button and an image in a button. |
| [SparkButtonSuccess](../rhodist-pilot-spark-android/spark-sparkbuttonsuccess.md) | spark | Jetpack Compose | 83.3 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | This one is an article and SparkButtonSuccess is a button. Only this one has a button in an article, a heading in an article and an image in an article. Only SparkButtonSuccess has a progress bar in a button and an image in a button. |
