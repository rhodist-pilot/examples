---
name: SegmentedGauge
repository: rhodist-pilot/spark-web
source: packages/components/src/segmented-gauge/SegmentedGauge.tsx
framework: React
written or installed: written
owner: none
score: 77.17
findings:
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
  - pluralization
  - semantic elements
  - small dependency tree
  - small files
  - translatable text
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SegmentedGauge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SegmentedGauge
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SegmentedGauge"]{0.5000, 1.0000, 0.8167, 1.0000, 0.7400, 0.1667, 0.9114, 0.8819, 0.4000, 0.1818, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 3.4 KB of code from outside its repository, mostly from class-variance-authority, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 319 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SegmentedGaugeContext"] --> c["SegmentedGauge"]
  p1["SegmentedGaugeLabel"] --> c
  p2["SegmentedGaugeSegment"] --> c
  p3["SegmentedGaugeTrack"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SegmentedGauge
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SegmentedGauge: [0.93, 0.50] radius: 8, color: #1a7f37
    WaProgressRing: [0.36, 0.44]
    CommandLoading: [0.28, 0.34]
    Progress · antd: [0.28, 0.56]
    WaProgressBar: [0.28, 0.45]
    Gauge: [0.25, 0.46]
    Meter · fixture/feature-npm-delivered: [0.25, 0.41]
    Meter · bits-ui: [0.22, 0.36]
    Progress · bits-ui: [0.22, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaProgressRing](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressring.md) | @awesome.me/webawesome | Lit | 73.8 | Both can keep a value within limits, carry a description, hold a value and carry a label. | Only this one can appear only sometimes. Only WaProgressRing has an icon in a progress bar and room for content in a progress bar. Not found in this one: what it is for. |
| [CommandLoading](../rhodist-pilot-bits-ui/bits-ui-commandloading.md) | bits-ui | Svelte | 67.6 | Both can keep a value within limits, hold a value, carry a label and appear only sometimes. | Only this one can carry a description. Only CommandLoading has room for content in a progress bar. Not found in this one: what it is for. |
| [Progress · antd](../rhodist-pilot-ant-design/antd-components-progress-progress-progress.md) | antd | React | 80.5 | Both can keep a value within limits, hold a value, carry a label and appear only sometimes. | Only this one can carry a description. Only Progress · antd has text in a progress bar, room for content in a progress bar and room for content in text. Not found in this one: what it is for. |
| [WaProgressBar](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressbar.md) | @awesome.me/webawesome | Lit | 74.5 | Both can keep a value within limits, hold a value, carry a label and appear only sometimes. | Only this one can carry a description. Only WaProgressBar has room for content in a progress bar. Not found in this one: what it is for. |
| [Gauge](../rhodist-pilot-known-components/fixture-feature-npm-delivered-gauge.md) | @fixture/feature-npm-delivered | React | 74.5 | Both can keep a value within limits, hold a value, carry a label and show content. | Only this one can carry a description and appear only sometimes. Not found in this one: what it is for. |
| [Meter · @fixture/feature-npm-delivered](../rhodist-pilot-known-components/fixture-feature-npm-delivered-meter.md) | @fixture/feature-npm-delivered | React | 71.8 | Both can keep a value within limits, hold a value, carry a label and show content. | Only this one can carry a description and appear only sometimes. Not found in this one: what it is for. |
| [Meter · bits-ui](../rhodist-pilot-bits-ui/bits-ui-meter.md) | bits-ui | Svelte | 69.0 | Both can keep a value within limits, hold a value, appear only sometimes and show content. | Only this one can carry a description and carry a label. Only Meter · bits-ui has room for content in a meter. Not found in this one: what it is for. |
| [Progress · bits-ui](../rhodist-pilot-bits-ui/bits-ui-progress.md) | bits-ui | Svelte | 69.0 | Both can keep a value within limits, hold a value, appear only sometimes and show content. | Only this one can carry a description and carry a label. Only Progress · bits-ui has room for content in a progress bar. Not found in this one: what it is for. |
