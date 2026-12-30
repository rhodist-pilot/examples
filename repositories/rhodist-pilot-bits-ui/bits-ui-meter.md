---
name: Meter
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/meter/components/meter.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 69.01
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Meter

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Meter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Meter"]{0.7500, 1.0000, 0.7619, 0.1939, 0.0000, 0.7857, 0.9167, 1.0000, 0.5714, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: child, children, id, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 27.7 KB of code from outside its repository, mostly from svelte-toolbelt, inline-style-parser, style-to-object. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Meter
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Meter · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Gauge: [0.67, 0.59]
    Meter · fixture/feature-npm-delivered: [0.67, 0.55]
    CircularMeter: [0.59, 0.75]
    Meter · spark-ui/components: [0.59, 0.74]
    MeterRoot: [0.57, 0.83]
    A11yCircularMeter: [0.31, 0.34]
    A11yMeter: [0.31, 0.34]
    SegmentedGauge: [0.22, 0.66]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Gauge](../rhodist-pilot-known-components/fixture-feature-npm-delivered-gauge.md) | @fixture/feature-npm-delivered | React | 74.5 | Both are meters. Both have a meter that can show content, keep a value within limits and hold a value. | Only this one can appear only sometimes, and has room for content in a meter and room for content. Only Gauge has a meter that can carry a label. |
| [Meter · @fixture/feature-npm-delivered](../rhodist-pilot-known-components/fixture-feature-npm-delivered-meter.md) | @fixture/feature-npm-delivered | React | 71.8 | Both are meters. Both have a meter that can show content, keep a value within limits and hold a value. | Only this one can appear only sometimes, and has room for content in a meter and room for content. Only Meter · @fixture/feature-npm-delivered has a meter that can carry a label. |
| [CircularMeter](../rhodist-pilot-spark-web/spark-ui-components-circularmeter.md) | @spark-ui/components | React | 83.9 | Both are meters. Both have a meter that can show content, keep a value within limits and hold a value. | Only this one can appear only sometimes, and has room for content in a meter. Only CircularMeter has a meter that can describe its value in words and carry a label. |
| [Meter · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-meter.md) | @spark-ui/components | React | 83.4 | Both are meters. Both have a meter that can show content, keep a value within limits and hold a value. | Only this one can appear only sometimes, and has room for content in a meter. Only Meter · @spark-ui/components has a meter that can describe its value in words and carry a label. |
| [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md) | @base-ui/react | React | 88.6 | Both are meters. Both have a meter that can show content, keep a value within limits and hold a value. | Only this one can appear only sometimes, and has room for content in a meter and room for content. Only MeterRoot has a meter that can describe its value in words and carry a label. |
| [A11yCircularMeter](../rhodist-pilot-spark-web/spark-a11ycircularmeter.md) | spark | React | 59.7 | Both have a meter that can show content, keep a value within limits and hold a value. | This one is a meter and A11yCircularMeter is a region. Only this one has room for content in a meter and room for content. Only A11yCircularMeter has a meter that can describe its value in words and carry a label, and has text that can be hidden. |
| [A11yMeter](../rhodist-pilot-spark-web/spark-a11ymeter.md) | spark | React | 59.7 | Both have a meter that can show content, keep a value within limits and hold a value. | This one is a meter and A11yMeter is a region. Only this one can appear only sometimes, and has room for content in a meter and room for content. Only A11yMeter has a meter that can describe its value in words and carry a label, and has text that can be hidden. |
| [SegmentedGauge](../rhodist-pilot-spark-web/spark-ui-components-segmentedgauge.md) | @spark-ui/components | React | 78.8 | Both can keep a value within limits, hold a value, appear only sometimes and show content. | Only this one has room for content in a meter. Only SegmentedGauge can carry a description and carry a label. Not found in SegmentedGauge: what it is for. |
