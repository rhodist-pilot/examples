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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 3.4 KB of code from outside its repository, most of it from class-variance-authority, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 319 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
