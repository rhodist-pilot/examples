---
name: BadgedBoxIntentPreview
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/badge/BadgedBox.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 80.38
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# BadgedBoxIntentPreview

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BadgedBoxIntentPreview
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["BadgedBoxIntentPreview"]{1.0000, 1.0000, 0.7500, 0.4375, 0.8600, 0.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: style, intent, hasStroke. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 2 usage examples. Add examples of common uses. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BadgedBox"] --> c["BadgedBoxIntentPreview"]
```

## Similarity

```mermaid
quadrantChart
    title BadgedBoxIntentPreview
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BadgedBoxIntentPreview: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverDemoHover: [0.64, 0.20]
    WipIllustration: [0.64, 0.24]
    CatalogTabBar: [0.61, 0.03]
    SnackBarContent: [0.61, 0.49]
    EmptyExamplesState: [0.60, 0.29]
    RatingSimple: [0.60, 0.64]
    RatingSimpleLarge: [0.60, 0.63]
    RatingSimpleSample: [0.60, 0.05]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PopoverDemoHover](../rhodist-pilot-bits-ui/docs-popoverdemohover.md) | docs | Svelte | 62.3 | Both have an image that can show an image or media and carry a label, and have text. | Only this one can show content, and has room for content. Not found in either: what it is for. |
| [WipIllustration](spark-catalog-wipillustration.md) | spark-catalog | Jetpack Compose | 64.6 | Both have an image that can show an image or media and carry a label, and have text. | Only this one can show content, and has room for content. Not found in either: what it is for. |
| [CatalogTabBar](spark-catalog-catalogtabbar.md) | spark-catalog | Jetpack Compose | 50.6 | Both have an image that can show an image or media and carry a label, and have room for content. | Only this one has text. Not found in either: what it is for. |
| [SnackBarContent](spark-snackbarcontent.md) | spark | Jetpack Compose | 79.5 | Both have an image that can show an image or media and carry a label, and have room for content. | Only this one has text. Not found in either: what it is for. |
| [EmptyExamplesState](spark-catalog-emptyexamplesstate.md) | spark-catalog | Jetpack Compose | 67.6 | Both have an image that can show an image or media and carry a label, and have text. | Only this one can show content, and has room for content. Only EmptyExamplesState can appear only sometimes. Not found in either: what it is for. |
| [RatingSimple](spark-ratingsimple.md) | spark | Jetpack Compose | 88.5 | Both have an image that can show an image or media and carry a label, and have text. | Only this one can show content, and has room for content. Only RatingSimple can appear only sometimes. Not found in either: what it is for. |
| [RatingSimpleLarge](spark-ratingsimplelarge.md) | spark | Jetpack Compose | 88.4 | Both have an image that can show an image or media and carry a label, and have text. | Only this one can show content, and has room for content. Only RatingSimpleLarge can appear only sometimes. Not found in either: what it is for. |
| [RatingSimpleSample](spark-catalog-ratingsimplesample.md) | spark-catalog | Jetpack Compose | 53.3 | Both have an image that can show an image or media and carry a label, and have text. | Only this one can show content, and has room for content. Only RatingSimpleSample can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
