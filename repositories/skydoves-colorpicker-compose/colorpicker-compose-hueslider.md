---
name: HueSlider
repository: skydoves/colorpicker-compose
source: commonMain/com/github/skydoves/colorpicker/compose/HueSlider.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 80.42
findings:
  - component description
  - composed content
  - few inputs
  - few runtime dependencies
  - form field name
  - form integration
  - input defaults
  - input naming
  - locale aware formatting
  - tree shakability
very similar components:
  - SteppedSlider
component version: 1.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# HueSlider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title HueSlider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["HueSlider"]{0.7500, 1.0000, 0.8583, 0.5714, 0.7619, 1.0000, 1.0000, 0.0000, 1.0000, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Input count.** The component takes 15 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: wheelImageBitmap (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title HueSlider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    HueSlider: [0.93, 0.50] radius: 8, color: #1a7f37
    SteppedSlider: [0.86, 0.47]
    SparkSlider: [0.54, 0.44]
    SliderConfigurationItemView: [0.52, 0.40]
    RangeSlider · material3: [0.51, 0.43]
    Slider · material3: [0.51, 0.41]
    LabelledSlider: [0.51, 0.23]
    RangeSlider · spark: [0.44, 0.62]
    Slider · spark: [0.44, 0.57]
```

The most similar is SteppedSlider. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SteppedSlider](../rhodist-pilot-spark-ios/spark-steppedslider.md) | Spark | UIKit | 78.7 | Both are sliders. Both have a slider that can change a value and hold a value. | — |
| [SparkSlider](../rhodist-pilot-spark-ios/sparkcomponentslider-sparkslider.md) | SparkComponentSlider | SwiftUI | 76.9 | Both are sliders. Both have a slider that can change a value and hold a value. | Only SparkSlider can be hidden, and has a slider that can move in steps and keep a value within limits. |
| [SliderConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-sliderconfigurationitemview.md) | SparkDemo | SwiftUI | 74.1 | Both are sliders. Both have a slider that can change a value and hold a value. | Only SliderConfigurationItemView can appear only sometimes, and has a slider that can move in steps and keep a value within limits. |
| [RangeSlider · material3](../compose-material3/material3-rangeslider.md) | material3 | Jetpack Compose | 76.3 | Both are sliders. Both have a slider that can change a value and hold a value. | Only RangeSlider · material3 has a slider that can be disabled, move in steps and keep a value within limits. |
| [Slider · material3](../compose-material3/material3-slider.md) | material3 | Jetpack Compose | 75.2 | Both are sliders. Both have a slider that can change a value and hold a value. | Only Slider · material3 has a slider that can be disabled, move in steps and keep a value within limits. |
| [LabelledSlider](../rhodist-pilot-spark-android/spark-catalog-labelledslider.md) | spark-catalog | Jetpack Compose | 64.1 | Both are sliders. Both have a slider that can change a value and hold a value. | Only LabelledSlider has a slider that can move in steps and keep a value within limits, and has text that can show content. |
| [RangeSlider · spark](../rhodist-pilot-spark-android/spark-rangeslider.md) | spark | Jetpack Compose | 87.3 | Both are sliders. Both have a slider that can change a value and hold a value. | Only RangeSlider · spark has a slider that can show content, be disabled and move in steps. |
| [Slider · spark](../rhodist-pilot-spark-android/spark-slider.md) | spark | Jetpack Compose | 84.5 | Both are sliders. Both have a slider that can change a value and hold a value. | Only Slider · spark has a slider that can show content, be disabled and move in steps. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
