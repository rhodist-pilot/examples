---
name: Gauge
repository: rhodist-pilot/known-components
source: feature-npm-delivered/src/Gauge/Gauge.tsx
framework: React
written or installed: written
owner: none
score: 74.53
findings:
  - changelog
  - composed content
  - edge case coverage
  - element access
  - example validity
  - few runtime dependencies
  - labels from page
  - semantic elements
  - state coverage
  - style overrides
  - test existence
  - usage examples
very similar components:
  - Meter
component version: 1.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Gauge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Gauge
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Gauge"]{0.6667, 1.0000, 0.8000, 0.5625, 0.0000, 0.9286, 1.0000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Valid examples.** Fix the syntax errors in the code examples. Invalid examples waste the consumer's time and erode trust in the rest of the documentation. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 0.1 KB of code from outside its repository, most of it from tiny-format. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Gauge
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Gauge: [0.93, 0.50] radius: 8, color: #1a7f37
    Meter · fixture/feature-npm-delivered: [0.89, 0.45]
    MeterRoot: [0.74, 0.74]
    CircularMeter: [0.72, 0.66]
    Meter · spark-ui/components: [0.72, 0.65]
    Meter · bits-ui: [0.67, 0.41]
    A11yMeter: [0.41, 0.25]
    A11yCircularMeter: [0.39, 0.25]
    SegmentedGauge: [0.25, 0.54]
```

The most similar is Meter · @fixture/feature-npm-delivered. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Meter · @fixture/feature-npm-delivered](fixture-feature-npm-delivered-meter.md) | @fixture/feature-npm-delivered | React | 71.8 | Both are meters. Both have a meter that can carry a label, show content, keep a value within limits and hold a value. | — |
| [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md) | @base-ui/react | React | 88.6 | Both are meters. Both have a meter that can carry a label, show content, keep a value within limits and hold a value. | Only MeterRoot has a meter that can describe its value in words. |
| [CircularMeter](../rhodist-pilot-spark-web/spark-ui-components-circularmeter.md) | @spark-ui/components | React | 83.9 | Both are meters. Both have a meter that can carry a label, show content, keep a value within limits and hold a value. | Only CircularMeter has a meter that can describe its value in words, and has room for content. |
| [Meter · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-meter.md) | @spark-ui/components | React | 83.4 | Both are meters. Both have a meter that can carry a label, show content, keep a value within limits and hold a value. | Only Meter · @spark-ui/components has a meter that can describe its value in words, and has room for content. |
| [Meter · bits-ui](../rhodist-pilot-bits-ui/bits-ui-meter.md) | bits-ui | Svelte | 69.0 | Both are meters. Both have a meter that can show content, keep a value within limits and hold a value. | Only this one has a meter that can carry a label. Only Meter · bits-ui can appear only sometimes, and has room for content in a meter and room for content. |
| [A11yMeter](../rhodist-pilot-spark-web/spark-a11ymeter.md) | spark | React | 59.7 | Both have a meter that can carry a label, show content, keep a value within limits and hold a value. | This one is a meter and A11yMeter is a region. Only A11yMeter has a meter that can describe its value in words, and has text that can be hidden and show content. |
| [A11yCircularMeter](../rhodist-pilot-spark-web/spark-a11ycircularmeter.md) | spark | React | 59.7 | Both have a meter that can carry a label, show content, keep a value within limits and hold a value. | This one is a meter and A11yCircularMeter is a region. Only A11yCircularMeter has a meter that can describe its value in words, and has text that can be hidden and show content. |
| [SegmentedGauge](../rhodist-pilot-spark-web/spark-ui-components-segmentedgauge.md) | @spark-ui/components | React | 77.2 | Both can keep a value within limits, hold a value, carry a label and show content. | Only SegmentedGauge can carry a description and appear only sometimes. Not found in SegmentedGauge: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
