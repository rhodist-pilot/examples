---
name: SparkRatingDisplay
repository: rhodist-pilot/spark-ios
source: Modules/Components/Rating/Sources/Core/Display/View/SwiftUI/SparkRatingDisplay.swift
framework: SwiftUI
written or installed: written
owner: none
score: 82.72
findings:
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few todos
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkRatingDisplay

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkRatingDisplay
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkRatingDisplay"]{1.0000, 1.0000, 0.7056, 0.5779, 0.9200, 1.0000, 0.9833, 1.0000, 0.0000, 0.1000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: additionalLabel, additionalText, countLabel, countText, label, text, valueLabel, valueText. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: additionalLabel (slot), countLabel (slot), label (slot), valueLabel (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["RatingStarView"] --> c["SparkRatingDisplay"]
  p1["SparkHStack"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SparkRatingDisplay
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkRatingDisplay: [0.93, 0.50] radius: 8, color: #1a7f37
    EmptyExamplesState: [0.49, 0.25]
    RatingSimple: [0.49, 0.60]
    RatingSimpleLarge: [0.49, 0.59]
    RatingSimpleSample: [0.49, 0.03]
    RatingStar: [0.49, 0.54]
    RatingStarSample: [0.49, 0.14]
    SparkRatingSmall: [0.49, 0.50]
    AccordionDemoHorizontalCards: [0.48, 0.11]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [EmptyExamplesState](../rhodist-pilot-spark-android/spark-catalog-emptyexamplesstate.md) | spark-catalog | Jetpack Compose | 67.6 | Both can carry a label and appear only sometimes, and have an image that can show an image or media. | Only this one has an image in a list and a list. Not found in either: what it is for. |
| [RatingSimple](../rhodist-pilot-spark-android/spark-ratingsimple.md) | spark | Jetpack Compose | 88.5 | Both can carry a label and appear only sometimes, and have an image that can show an image or media. | Only this one has an image in a list and a list. Not found in either: what it is for. |
| [RatingSimpleLarge](../rhodist-pilot-spark-android/spark-ratingsimplelarge.md) | spark | Jetpack Compose | 88.4 | Both can carry a label and appear only sometimes, and have an image that can show an image or media. | Only this one has an image in a list and a list. Not found in either: what it is for. |
| [RatingSimpleSample](../rhodist-pilot-spark-android/spark-catalog-ratingsimplesample.md) | spark-catalog | Jetpack Compose | 53.3 | Both can carry a label and appear only sometimes, and have an image that can show an image or media. | Only this one has an image in a list and a list. Not found in either: what it is for. |
| [RatingStar](../rhodist-pilot-spark-android/spark-ratingstar.md) | spark | Jetpack Compose | 85.3 | Both can carry a label and appear only sometimes, and have an image that can show an image or media. | Only this one has an image in a list and a list. Not found in this one: what it is for. |
| [RatingStarSample](../rhodist-pilot-spark-android/spark-catalog-ratingstarsample.md) | spark-catalog | Jetpack Compose | 61.3 | Both can carry a label and appear only sometimes, and have an image that can show an image or media. | Only this one has an image in a list and a list. Not found in either: what it is for. |
| [SparkRatingSmall](../rhodist-pilot-spark-android/spark-sparkratingsmall.md) | spark | Jetpack Compose | 82.9 | Both can carry a label and appear only sometimes, and have an image that can show an image or media. | Only this one has an image in a list and a list. Not found in either: what it is for. |
| [AccordionDemoHorizontalCards](../rhodist-pilot-bits-ui/docs-accordiondemohorizontalcards.md) | docs | Svelte | 59.1 | Both can carry a label and appear only sometimes, and have an image that can show an image or media. | Only this one has an image in a list and a list. Only AccordionDemoHorizontalCards can show content. Not found in either: what it is for. |
