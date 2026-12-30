---
name: A11yCircularMeter
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/CircularMeter.tsx
framework: React
written or installed: written
owner: none
score: 59.71
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - license compatibility
  - small dependency tree
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components:
  - A11yMeter
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# A11yCircularMeter

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yCircularMeter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yCircularMeter"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 5 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 39.2 KB of code from outside its repository, mostly from @base-ui/react, @base-ui/utils, class-variance-authority. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["CircularMeter"] --> c["A11yCircularMeter"]
  p1["CircularMeter.Content"] --> c
  p2["CircularMeter.Label"] --> c
  p3["CircularMeter.Track"] --> c
  p4["CircularMeter.Value"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yCircularMeter
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yCircularMeter: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yMeter: [0.84, 0.50]
    MeterRoot: [0.51, 0.97]
    CircularMeter: [0.51, 0.90]
    Meter · spark-ui/components: [0.51, 0.89]
    Gauge: [0.39, 0.75]
    Meter · fixture/feature-npm-delivered: [0.39, 0.70]
    Meter · bits-ui: [0.31, 0.66]
    A11yProgress: [0.30, 0.50]
```

The most similar is A11yMeter. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yMeter](spark-a11ymeter.md) | spark | React | 59.7 | Both are regions. Both have a meter that can describe its value in words, carry a label, show content and keep a value within limits. | Only this one can appear only sometimes, and has room for content in an icon and an icon in a region. |
| [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md) | @base-ui/react | React | 88.6 | Both have a meter that can describe its value in words, carry a label, show content and keep a value within limits. | This one is a region and MeterRoot is a meter. Only this one has text that can be hidden and show content, and has a meter in a region. |
| [CircularMeter](spark-ui-components-circularmeter.md) | @spark-ui/components | React | 83.9 | Both have a meter that can describe its value in words, carry a label, show content and keep a value within limits. | This one is a region and CircularMeter is a meter. Only this one has text that can be hidden and show content, and has a meter in a region. Only CircularMeter has room for content. |
| [Meter · @spark-ui/components](spark-ui-components-meter.md) | @spark-ui/components | React | 83.4 | Both have a meter that can describe its value in words, carry a label, show content and keep a value within limits. | This one is a region and Meter · @spark-ui/components is a meter. Only this one has text that can be hidden and show content, and has a meter in a region. Only Meter · @spark-ui/components has room for content. |
| [Gauge](../rhodist-pilot-known-components/fixture-feature-npm-delivered-gauge.md) | @fixture/feature-npm-delivered | React | 74.5 | Both have a meter that can carry a label, show content, keep a value within limits and hold a value. | This one is a region and Gauge is a meter. Only this one has a meter that can describe its value in words, and has text that can be hidden and show content. |
| [Meter · @fixture/feature-npm-delivered](../rhodist-pilot-known-components/fixture-feature-npm-delivered-meter.md) | @fixture/feature-npm-delivered | React | 71.8 | Both have a meter that can carry a label, show content, keep a value within limits and hold a value. | This one is a region and Meter · @fixture/feature-npm-delivered is a meter. Only this one has a meter that can describe its value in words, and has text that can be hidden and show content. |
| [Meter · bits-ui](../rhodist-pilot-bits-ui/bits-ui-meter.md) | bits-ui | Svelte | 69.0 | Both have a meter that can show content, keep a value within limits and hold a value. | This one is a region and Meter · bits-ui is a meter. Only this one has a meter that can describe its value in words and carry a label, and has text that can be hidden. Only Meter · bits-ui has room for content in a meter and room for content. |
| [A11yProgress](spark-a11yprogress.md) | spark | React | 59.7 | Both are regions. Both can describe its value in words, keep a value within limits, hold a value and carry a label. | Only this one has a meter that can describe its value in words, carry a label and show content. Only A11yProgress has a progress bar that can describe its value in words, show content and carry a label. |
