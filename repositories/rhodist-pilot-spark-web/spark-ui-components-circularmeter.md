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
rhodist version: source-104857db1256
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, className, value, max, min, intent, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `CircularMeter.stories.tsx:48`: Missing "key" prop for element in iterator.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
