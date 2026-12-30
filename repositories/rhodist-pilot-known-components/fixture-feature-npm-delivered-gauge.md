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
rhodist version: source-253f0ffe9790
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Valid examples.** Some code examples contain errors, so copying them won't work. Fix the syntax errors. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 0.1 KB of code from outside its repository, mostly from tiny-format. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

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
    SegmentedGauge: [0.25, 0.57]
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
| [SegmentedGauge](../rhodist-pilot-spark-web/spark-ui-components-segmentedgauge.md) | @spark-ui/components | React | 78.8 | Both can keep a value within limits, hold a value, carry a label and show content. | Only SegmentedGauge can carry a description and appear only sometimes. Not found in SegmentedGauge: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
