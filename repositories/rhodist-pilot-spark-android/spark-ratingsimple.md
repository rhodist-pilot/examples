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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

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
