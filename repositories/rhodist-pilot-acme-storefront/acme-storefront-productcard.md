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
rhodist version: source-104857db1256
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

- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Hardcoded values.** The styles contain 8 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
