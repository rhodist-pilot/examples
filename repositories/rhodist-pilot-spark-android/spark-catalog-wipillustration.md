---
name: WipIllustration
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/WipIllustration.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 64.56
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - test existence
  - text overflow handling
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# WipIllustration

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WipIllustration
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["WipIllustration"]{1.0000, 1.0000, 0.3750, 0.0000, 0.0000, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Illustration"] --> c["WipIllustration"]
```

## Similarity

```mermaid
quadrantChart
    title WipIllustration
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WipIllustration: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverDemoHover: [0.67, 0.46]
    BadgedBoxIntentPreview: [0.64, 0.76]
    EmptyExamplesState: [0.63, 0.55]
    RatingSimple: [0.63, 0.90]
    RatingSimpleLarge: [0.63, 0.90]
    RatingSimpleSample: [0.63, 0.31]
    SparkRatingSmall: [0.63, 0.81]
    ActiveIcon: [0.59, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PopoverDemoHover](../rhodist-pilot-bits-ui/docs-popoverdemohover.md) | docs | Svelte | 62.3 | Both have an image that can show an image or media and carry a label, and have text. | Not found in either: what it is for. |
| [BadgedBoxIntentPreview](spark-badgedboxintentpreview.md) | spark | Jetpack Compose | 80.4 | Both have an image that can show an image or media and carry a label, and have text. | Only BadgedBoxIntentPreview can show content, and has room for content. Not found in either: what it is for. |
| [EmptyExamplesState](spark-catalog-emptyexamplesstate.md) | spark-catalog | Jetpack Compose | 67.6 | Both have an image that can show an image or media and carry a label, and have text. | Only EmptyExamplesState can appear only sometimes. Not found in either: what it is for. |
| [RatingSimple](spark-ratingsimple.md) | spark | Jetpack Compose | 88.5 | Both have an image that can show an image or media and carry a label, and have text. | Only RatingSimple can appear only sometimes. Not found in either: what it is for. |
| [RatingSimpleLarge](spark-ratingsimplelarge.md) | spark | Jetpack Compose | 88.4 | Both have an image that can show an image or media and carry a label, and have text. | Only RatingSimpleLarge can appear only sometimes. Not found in either: what it is for. |
| [RatingSimpleSample](spark-catalog-ratingsimplesample.md) | spark-catalog | Jetpack Compose | 53.3 | Both have an image that can show an image or media and carry a label, and have text. | Only RatingSimpleSample can appear only sometimes. Not found in either: what it is for. |
| [SparkRatingSmall](spark-sparkratingsmall.md) | spark | Jetpack Compose | 82.9 | Both have an image that can show an image or media and carry a label, and have text. | Only SparkRatingSmall can appear only sometimes. Not found in either: what it is for. |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both have an image that can show an image or media and carry a label. | Only this one has text. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
