---
name: Slider
repository: compose/material3
source: commonMain/androidx/compose/material3/Slider.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 75.21
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - few runtime dependencies
  - form field name
  - loading state handling
  - locale aware formatting
  - no dead code
  - simple functions
  - small files
  - tree shakability
very similar components:
  - RangeSlider · material3
  - RangeSlider · spark
  - Slider · spark
  - SparkRangeSlider
  - SparkSlider · spark
  - SparkSlider · SparkComponentSlider
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Slider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Slider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Slider"]{0.7895, 1.0000, 0.9286, 0.5714, 0.5477, 0.4500, 1.0000, 0.0000, 0.7500, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 65. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 2361 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Dead code.** Remove the 4 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title Slider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Slider · material3: [0.93, 0.50] radius: 8, color: #1a7f37
    RangeSlider · material3: [0.89, 0.52]
    RangeSlider · spark: [0.78, 0.70]
    Slider · spark: [0.78, 0.66]
    SparkRangeSlider: [0.78, 0.60]
    SparkSlider · spark: [0.78, 0.55]
    SparkSlider · SparkComponentSlider: [0.75, 0.53]
    SliderConfigurationItemView: [0.73, 0.48]
    LabelledSlider: [0.72, 0.31]
```

The most similar is RangeSlider · material3. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RangeSlider · material3](material3-rangeslider.md) | material3 | Jetpack Compose | 76.3 | Both are sliders. Both have a slider that can be disabled, move in steps, change a value and keep a value within limits. | — |
| [RangeSlider · spark](../rhodist-pilot-spark-android/spark-rangeslider.md) | spark | Jetpack Compose | 87.3 | Both are sliders. Both have a slider that can be disabled, move in steps, change a value and keep a value within limits. | Only RangeSlider · spark has a slider that can show content, and has room for content in a slider. |
| [Slider · spark](../rhodist-pilot-spark-android/spark-slider.md) | spark | Jetpack Compose | 84.5 | Both are sliders. Both have a slider that can be disabled, move in steps, change a value and keep a value within limits. | Only Slider · spark has a slider that can show content, and has room for content in a slider. |
| [SparkRangeSlider](../rhodist-pilot-spark-android/spark-sparkrangeslider.md) | spark | Jetpack Compose | 81.0 | Both are sliders. Both have a slider that can be disabled, move in steps, change a value and keep a value within limits. | Only SparkRangeSlider has a slider that can show content, and has room for content in a slider. |
| [SparkSlider · spark](../rhodist-pilot-spark-android/spark-sparkslider.md) | spark | Jetpack Compose | 78.5 | Both are sliders. Both have a slider that can be disabled, move in steps, change a value and keep a value within limits. | Only SparkSlider · spark has a slider that can show content, and has room for content in a slider. |
| [SparkSlider · SparkComponentSlider](../rhodist-pilot-spark-ios/sparkcomponentslider-sparkslider.md) | SparkComponentSlider | SwiftUI | 76.9 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has a slider that can be disabled. Only SparkSlider · SparkComponentSlider can be hidden and appear only sometimes. |
| [SliderConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-sliderconfigurationitemview.md) | SparkDemo | SwiftUI | 74.1 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has a slider that can be disabled. Only SliderConfigurationItemView can appear only sometimes, and has text. |
| [LabelledSlider](../rhodist-pilot-spark-android/spark-catalog-labelledslider.md) | spark-catalog | Jetpack Compose | 64.1 | Both are sliders. Both have a slider that can move in steps, change a value, keep a value within limits and hold a value. | Only this one has a slider that can be disabled. Only LabelledSlider has text that can show content. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
