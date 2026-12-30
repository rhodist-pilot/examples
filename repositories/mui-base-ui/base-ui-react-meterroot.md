---
name: MeterRoot
repository: mui/base-ui
source: meter/root/MeterRoot.mjs
framework: React
written or installed: installed
author: MUI Team
score: 88.64
findings:
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
very similar components:
  - CircularMeter
  - Meter
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# MeterRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MeterRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MeterRoot"]{0.7500, 1.0000, 0.8537, 0.9481, 0.8572, 0.9167, 1.0000, 0.4000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `MeterRoot.mjs:26`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `MeterRoot.mjs:27`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `MeterRoot.mjs:29`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Documentation

- **Input documentation.** Undocumented inputs: children. Say what each one controls, which values it accepts and its default. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["MeterRootContext.Provider"] --> c["MeterRoot"]
  c --> u0["CircularMeter"]
  c --> u1["Meter"]
```

**Components built on MeterRoot**

- [CircularMeter](../rhodist-pilot-spark-web/spark-ui-components-circularmeter.md)
- [Meter](../rhodist-pilot-spark-web/spark-ui-components-meter.md)

## Similarity

```mermaid
quadrantChart
    title MeterRoot
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MeterRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    CircularMeter: [0.87, 0.42]
    Meter · spark-ui/components: [0.87, 0.41]
    Gauge: [0.74, 0.26]
    Meter · fixture/feature-npm-delivered: [0.74, 0.22]
    Meter · bits-ui: [0.57, 0.17]
    A11yMeter: [0.54, 0.03]
    A11yCircularMeter: [0.51, 0.03]
    SegmentedGauge: [0.17, 0.34]
```

The most similar is CircularMeter. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CircularMeter](../rhodist-pilot-spark-web/spark-ui-components-circularmeter.md) | @spark-ui/components | React | 83.9 | Both are meters. Both have a meter that can describe its value in words, carry a label, show content and keep a value within limits. | Only CircularMeter has room for content. |
| [Meter · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-meter.md) | @spark-ui/components | React | 83.4 | Both are meters. Both have a meter that can describe its value in words, carry a label, show content and keep a value within limits. | Only Meter · @spark-ui/components has room for content. |
| [Gauge](../rhodist-pilot-known-components/fixture-feature-npm-delivered-gauge.md) | @fixture/feature-npm-delivered | React | 74.5 | Both are meters. Both have a meter that can carry a label, show content, keep a value within limits and hold a value. | Only this one has a meter that can describe its value in words. |
| [Meter · @fixture/feature-npm-delivered](../rhodist-pilot-known-components/fixture-feature-npm-delivered-meter.md) | @fixture/feature-npm-delivered | React | 71.8 | Both are meters. Both have a meter that can carry a label, show content, keep a value within limits and hold a value. | Only this one has a meter that can describe its value in words. |
| [Meter · bits-ui](../rhodist-pilot-bits-ui/bits-ui-meter.md) | bits-ui | Svelte | 69.0 | Both are meters. Both have a meter that can show content, keep a value within limits and hold a value. | Only this one has a meter that can describe its value in words and carry a label. Only Meter · bits-ui can appear only sometimes, and has room for content in a meter and room for content. |
| [A11yMeter](../rhodist-pilot-spark-web/spark-a11ymeter.md) | spark | React | 59.7 | Both have a meter that can describe its value in words, carry a label, show content and keep a value within limits. | This one is a meter and A11yMeter is a region. Only A11yMeter has text that can be hidden and show content, and has a meter in a region. |
| [A11yCircularMeter](../rhodist-pilot-spark-web/spark-a11ycircularmeter.md) | spark | React | 59.7 | Both have a meter that can describe its value in words, carry a label, show content and keep a value within limits. | This one is a meter and A11yCircularMeter is a region. Only A11yCircularMeter has text that can be hidden and show content, and has a meter in a region. |
| [SegmentedGauge](../rhodist-pilot-spark-web/spark-ui-components-segmentedgauge.md) | @spark-ui/components | React | 78.8 | Both can keep a value within limits, hold a value, carry a label and show content. | Only this one has a meter that can describe its value in words. Only SegmentedGauge can carry a description and appear only sometimes. Not found in SegmentedGauge: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
