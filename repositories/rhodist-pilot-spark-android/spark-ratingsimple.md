---
name: RatingSimple
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingSmall.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 88.49
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# RatingSimple

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RatingSimple
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["RatingSimple"]{1.0000, 0.9500, 0.6250, 0.8600, 0.3334, 1.0000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkRatingSmall"] --> c["RatingSimple"]
  c --> u0["RatingSimpleSample"]
```

**Components built on RatingSimple**

- [RatingSimpleSample](spark-catalog-ratingsimplesample.md)

## Similarity

```mermaid
quadrantChart
    title RatingSimple
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RatingSimple: [0.93, 0.50] radius: 8, color: #1a7f37
    EmptyExamplesState: [0.68, 0.15]
    RatingSimpleLarge: [0.68, 0.50]
    RatingSimpleSample: [0.68, 0.03]
    SparkRatingSmall: [0.68, 0.41]
    PopoverDemoHover: [0.63, 0.06]
    WipIllustration: [0.63, 0.10]
    BadgedBoxIntentPreview: [0.60, 0.36]
    RatingStar: [0.60, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [EmptyExamplesState](spark-catalog-emptyexamplesstate.md) | spark-catalog | Jetpack Compose | 67.6 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text. | Not found in either: what it is for. |
| [RatingSimpleLarge](spark-ratingsimplelarge.md) | spark | Jetpack Compose | 88.4 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text. | Not found in either: what it is for. |
| [RatingSimpleSample](spark-catalog-ratingsimplesample.md) | spark-catalog | Jetpack Compose | 53.3 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text. | Not found in either: what it is for. |
| [SparkRatingSmall](spark-sparkratingsmall.md) | spark | Jetpack Compose | 82.9 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text. | Not found in either: what it is for. |
| [PopoverDemoHover](../rhodist-pilot-bits-ui/docs-popoverdemohover.md) | docs | Svelte | 62.3 | Both have an image that can show an image or media and carry a label, and have text. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [WipIllustration](spark-catalog-wipillustration.md) | spark-catalog | Jetpack Compose | 64.6 | Both have an image that can show an image or media and carry a label, and have text. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [BadgedBoxIntentPreview](spark-badgedboxintentpreview.md) | spark | Jetpack Compose | 80.4 | Both have an image that can show an image or media and carry a label, and have text. | Only this one can appear only sometimes. Only BadgedBoxIntentPreview can show content, and has room for content. Not found in either: what it is for. |
| [RatingStar](spark-ratingstar.md) | spark | Jetpack Compose | 85.3 | Both can appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one has text. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
