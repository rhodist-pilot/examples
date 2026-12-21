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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: child, children, id, ref. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 27.7 KB of code from outside its repository, most of it from svelte-toolbelt, inline-style-parser, style-to-object. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
    SegmentedGauge: [0.22, 0.64]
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
| [SegmentedGauge](../rhodist-pilot-spark-web/spark-ui-components-segmentedgauge.md) | @spark-ui/components | React | 77.2 | Both can keep a value within limits, hold a value, appear only sometimes and show content. | Only this one has room for content in a meter. Only SegmentedGauge can carry a description and carry a label. Not found in SegmentedGauge: what it is for. |
