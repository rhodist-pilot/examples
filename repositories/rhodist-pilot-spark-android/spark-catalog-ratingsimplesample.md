---
name: RatingSimpleSample
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/rating/RatingExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 53.32
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - state coverage
  - style overrides
  - test existence
  - text overflow handling
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# RatingSimpleSample

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RatingSimpleSample
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["RatingSimpleSample"]{1.0000, 0.5000, 0.1000, 0.0000, 0.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RatingSimple"] --> c["RatingSimpleSample"]
  p1["RatingSimpleLarge"] --> c
```

## Similarity

```mermaid
quadrantChart
    title RatingSimpleSample
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RatingSimpleSample: [0.93, 0.50] radius: 8, color: #1a7f37
    EmptyExamplesState: [0.68, 0.74]
    RatingSimple: [0.68, 0.97]
    RatingSimpleLarge: [0.68, 0.97]
    SparkRatingSmall: [0.68, 0.97]
    PopoverDemoHover: [0.63, 0.65]
    WipIllustration: [0.63, 0.69]
    BadgedBoxIntentPreview: [0.60, 0.95]
    RatingStar: [0.60, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [EmptyExamplesState](spark-catalog-emptyexamplesstate.md) | spark-catalog | Jetpack Compose | 67.6 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text. | Not found in either: what it is for. |
| [RatingSimple](spark-ratingsimple.md) | spark | Jetpack Compose | 88.5 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text. | Not found in either: what it is for. |
| [RatingSimpleLarge](spark-ratingsimplelarge.md) | spark | Jetpack Compose | 88.4 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text. | Not found in either: what it is for. |
| [SparkRatingSmall](spark-sparkratingsmall.md) | spark | Jetpack Compose | 82.9 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text. | Not found in either: what it is for. |
| [PopoverDemoHover](../rhodist-pilot-bits-ui/docs-popoverdemohover.md) | docs | Svelte | 62.3 | Both have an image that can show an image or media and carry a label, and have text. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [WipIllustration](spark-catalog-wipillustration.md) | spark-catalog | Jetpack Compose | 64.6 | Both have an image that can show an image or media and carry a label, and have text. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [BadgedBoxIntentPreview](spark-badgedboxintentpreview.md) | spark | Jetpack Compose | 80.4 | Both have an image that can show an image or media and carry a label, and have text. | Only this one can appear only sometimes. Only BadgedBoxIntentPreview can show content, and has room for content. Not found in either: what it is for. |
| [RatingStar](spark-ratingstar.md) | spark | Jetpack Compose | 85.3 | Both can appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one has text. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
