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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 7 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 8.5 KB of code from outside its repository, most of it from phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
