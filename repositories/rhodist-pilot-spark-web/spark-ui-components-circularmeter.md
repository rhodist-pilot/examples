---
name: CircularMeter
repository: rhodist-pilot/spark-web
source: packages/components/src/circular-meter/CircularMeter.tsx
framework: React
written or installed: written
owner: none
score: 83.89
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - Meter
  - MeterRoot
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# CircularMeter

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CircularMeter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["CircularMeter"]{1.0000, 1.0000, 0.9259, 0.6375, 0.7000, 0.1667, 0.9167, 0.8819, 1.0000, 0.6000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, className, value, max, min, intent, children. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `CircularMeter.stories.tsx:48`: Missing "key" prop for element in iterator.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BaseMeter.Root"] --> c["CircularMeter"]
  p1["CircularMeterContext"] --> c
  c --> u0["A11yCircularMeter"]
```

**Components built on CircularMeter**

- [A11yCircularMeter](spark-a11ycircularmeter.md)

## Similarity

```mermaid
quadrantChart
    title CircularMeter
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CircularMeter: [0.93, 0.50] radius: 8, color: #1a7f37
    Meter · spark-ui/components: [0.89, 0.49]
    MeterRoot: [0.87, 0.58]
    Gauge: [0.72, 0.34]
    Meter · fixture/feature-npm-delivered: [0.72, 0.30]
    Meter · bits-ui: [0.59, 0.25]
    A11yMeter: [0.53, 0.10]
    A11yCircularMeter: [0.51, 0.10]
    SegmentedGauge: [0.17, 0.39]
```

The most similar is Meter · @spark-ui/components. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Meter · @spark-ui/components](spark-ui-components-meter.md) | @spark-ui/components | React | 83.4 | Both are meters. Both have a meter that can describe its value in words, carry a label, show content and keep a value within limits. | — |
| [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md) | @base-ui/react | React | 88.6 | Both are meters. Both have a meter that can describe its value in words, carry a label, show content and keep a value within limits. | Only this one has room for content. |
| [Gauge](../rhodist-pilot-known-components/fixture-feature-npm-delivered-gauge.md) | @fixture/feature-npm-delivered | React | 74.5 | Both are meters. Both have a meter that can carry a label, show content, keep a value within limits and hold a value. | Only this one has a meter that can describe its value in words, and has room for content. |
| [Meter · @fixture/feature-npm-delivered](../rhodist-pilot-known-components/fixture-feature-npm-delivered-meter.md) | @fixture/feature-npm-delivered | React | 71.8 | Both are meters. Both have a meter that can carry a label, show content, keep a value within limits and hold a value. | Only this one has a meter that can describe its value in words, and has room for content. |
| [Meter · bits-ui](../rhodist-pilot-bits-ui/bits-ui-meter.md) | bits-ui | Svelte | 69.0 | Both are meters. Both have a meter that can show content, keep a value within limits and hold a value. | Only this one has a meter that can describe its value in words and carry a label. Only Meter · bits-ui can appear only sometimes, and has room for content in a meter. |
| [A11yMeter](spark-a11ymeter.md) | spark | React | 59.7 | Both have a meter that can describe its value in words, carry a label, show content and keep a value within limits. | This one is a meter and A11yMeter is a region. Only this one has room for content. Only A11yMeter has text that can be hidden and show content, and has a meter in a region. |
| [A11yCircularMeter](spark-a11ycircularmeter.md) | spark | React | 59.7 | Both have a meter that can describe its value in words, carry a label, show content and keep a value within limits. | This one is a meter and A11yCircularMeter is a region. Only this one has room for content. Only A11yCircularMeter has text that can be hidden and show content, and has a meter in a region. |
| [SegmentedGauge](spark-ui-components-segmentedgauge.md) | @spark-ui/components | React | 77.2 | Both can keep a value within limits, hold a value, carry a label and show content. | Only this one has a meter that can describe its value in words. Only SegmentedGauge can carry a description and appear only sometimes. Not found in SegmentedGauge: what it is for. |
