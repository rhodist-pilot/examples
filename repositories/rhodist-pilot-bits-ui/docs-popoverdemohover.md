---
name: PopoverDemoHover
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/popover-demo-hover.svelte
framework: Svelte
written or installed: written
owner: none
score: 62.31
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - import hygiene
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# PopoverDemoHover

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PopoverDemoHover
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["PopoverDemoHover"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 7 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 8.5 KB of code from outside its repository, mostly from phosphor-svelte. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Button.Root"] --> c["PopoverDemoHover"]
  p1["Calendar"] --> c
  p2["MapPin"] --> c
  p3["Popover.Content"] --> c
  p4["Popover.Portal"] --> c
  p5["Popover.Root"] --> c
  p6["Popover.Trigger"] --> c
  p7["Separator.Root"] --> c
```

## Similarity

```mermaid
quadrantChart
    title PopoverDemoHover
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PopoverDemoHover: [0.93, 0.50] radius: 8, color: #1a7f37
    WipIllustration: [0.67, 0.54]
    BadgedBoxIntentPreview: [0.64, 0.80]
    EmptyExamplesState: [0.63, 0.59]
    RatingSimple: [0.63, 0.94]
    RatingSimpleLarge: [0.63, 0.93]
    RatingSimpleSample: [0.63, 0.35]
    SparkRatingSmall: [0.63, 0.84]
    ActiveIcon: [0.59, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WipIllustration](../rhodist-pilot-spark-android/spark-catalog-wipillustration.md) | spark-catalog | Jetpack Compose | 64.6 | Both have an image that can show an image or media and carry a label, and have text. | Not found in either: what it is for. |
| [BadgedBoxIntentPreview](../rhodist-pilot-spark-android/spark-badgedboxintentpreview.md) | spark | Jetpack Compose | 80.4 | Both have an image that can show an image or media and carry a label, and have text. | Only BadgedBoxIntentPreview can show content, and has room for content. Not found in either: what it is for. |
| [EmptyExamplesState](../rhodist-pilot-spark-android/spark-catalog-emptyexamplesstate.md) | spark-catalog | Jetpack Compose | 67.6 | Both have an image that can show an image or media and carry a label, and have text. | Only EmptyExamplesState can appear only sometimes. Not found in either: what it is for. |
| [RatingSimple](../rhodist-pilot-spark-android/spark-ratingsimple.md) | spark | Jetpack Compose | 88.5 | Both have an image that can show an image or media and carry a label, and have text. | Only RatingSimple can appear only sometimes. Not found in either: what it is for. |
| [RatingSimpleLarge](../rhodist-pilot-spark-android/spark-ratingsimplelarge.md) | spark | Jetpack Compose | 88.4 | Both have an image that can show an image or media and carry a label, and have text. | Only RatingSimpleLarge can appear only sometimes. Not found in either: what it is for. |
| [RatingSimpleSample](../rhodist-pilot-spark-android/spark-catalog-ratingsimplesample.md) | spark-catalog | Jetpack Compose | 53.3 | Both have an image that can show an image or media and carry a label, and have text. | Only RatingSimpleSample can appear only sometimes. Not found in either: what it is for. |
| [SparkRatingSmall](../rhodist-pilot-spark-android/spark-sparkratingsmall.md) | spark | Jetpack Compose | 82.9 | Both have an image that can show an image or media and carry a label, and have text. | Only SparkRatingSmall can appear only sometimes. Not found in either: what it is for. |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both have an image that can show an image or media and carry a label. | Only this one has text. Not found in this one: what it is for. |
