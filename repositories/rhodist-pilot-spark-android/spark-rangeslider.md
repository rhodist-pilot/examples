---
name: RangeSlider
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/slider/RangeSlider.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 87.35
findings:
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - locale aware formatting
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - RangeSlider · material3
  - Slider · material3
  - Slider · spark
  - SparkRangeSlider
  - SparkSlider
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# RangeSlider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RangeSlider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["RangeSlider"]{1.0000, 1.0000, 0.9375, 0.7847, 0.8923, 0.3334, 1.0000, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Documentation

- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: rounded. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["SparkRangeSlider"] --> c["RangeSlider"]
```

## Similarity

```mermaid
quadrantChart
    title RangeSlider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RangeSlider · spark: [0.93, 0.50] radius: 8, color: #1a7f37
    Slider · spark: [0.90, 0.45]
    SparkRangeSlider: [0.90, 0.39]
    SparkSlider · spark: [0.90, 0.35]
    RangeSlider · material3: [0.78, 0.32]
    Slider · material3: [0.78, 0.30]
    SparkSlider · SparkComponentSlider: [0.65, 0.33]
    SliderConfigurationItemView: [0.65, 0.28]
    LabelledSlider: [0.64, 0.11]
```

The most similar is Slider · spark. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Slider · spark](spark-slider.md) | spark | Jetpack Compose | 84.5 | Both are sliders. Both have a slider that can show content, be disabled, move in steps and change a value. | — |
| [SparkRangeSlider](spark-sparkrangeslider.md) | spark | Jetpack Compose | 81.0 | Both are sliders. Both have a slider that can show content, be disabled, move in steps and change a value. | — |
| [SparkSlider · spark](spark-sparkslider.md) | spark | Jetpack Compose | 78.5 | Both are sliders. Both have a slider that can show content, be disabled, move in steps and change a value. | — |
| [RangeSlider · material3](../compose-material3/material3-rangeslider.md) | material3 | Jetpack Compose | 76.3 | Both are sliders. Both have a slider that can be disabled, move in steps, change a value and keep a value within limits. | Only this one has a slider that can show content, and has room for content in a slider. |
| [Slider · material3](../compose-material3/material3-slider.md) | material3 | Jetpack Compose | 75.2 | Both are sliders. Both have a slider that can be disabled, move in steps, change a value and keep a value within limits. | Only this one has a slider that can show content, and has room for content in a slider. |
| [SparkSlider · SparkComponentSlider](../rhodist-pilot-spark-ios/sparkcomponentslider-sparkslider.md) | SparkComponentSlider | SwiftUI | 76.9 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has a slider that can show content and be disabled, and has room for content in a slider. Only SparkSlider · SparkComponentSlider can be hidden and appear only sometimes. |
| [SliderConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-sliderconfigurationitemview.md) | SparkDemo | SwiftUI | 74.1 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has a slider that can show content and be disabled, and has room for content in a slider. Only SliderConfigurationItemView can appear only sometimes, and has text. |
| [LabelledSlider](spark-catalog-labelledslider.md) | spark-catalog | Jetpack Compose | 64.1 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has a slider that can show content and be disabled, and has room for content in a slider. Only LabelledSlider has text that can show content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
