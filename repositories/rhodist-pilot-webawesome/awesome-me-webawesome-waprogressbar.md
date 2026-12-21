---
name: WaProgressBar
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/progress-bar/progress-bar.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 74.47
findings:
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - labels from page
  - no known vulnerabilities
  - semantic elements
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - CommandLoading
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# WaProgressBar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaProgressBar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaProgressBar"]{0.6667, 1.0000, 0.8667, 0.2857, 0.7000, 0.1667, 0.9167, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 22105 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 5692 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: label. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaProgressBar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaProgressBar: [0.93, 0.50] radius: 8, color: #1a7f37
    CommandLoading: [0.77, 0.39]
    Progress · bits-ui: [0.62, 0.41]
    Progress · antd: [0.61, 0.60]
    WaProgressRing: [0.60, 0.49]
    ProgressRoot: [0.59, 0.74]
    Progress · spark-ui/components: [0.58, 0.60]
    ProgressIcon: [0.55, 0.58]
    Progress · antd: [0.52, 0.38]
```

The most similar is CommandLoading. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CommandLoading](../rhodist-pilot-bits-ui/bits-ui-commandloading.md) | bits-ui | Svelte | 67.6 | Both are progress bars. Both have a progress bar that can carry a label, keep a value within limits and hold a value, and have room for content in a progress bar. | Only CommandLoading has a progress bar that can show content, and has room for content. |
| [Progress · bits-ui](../rhodist-pilot-bits-ui/bits-ui-progress.md) | bits-ui | Svelte | 69.0 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value, and have room for content in a progress bar. | Only this one has a progress bar that can carry a label. Only Progress · bits-ui has a progress bar that can show content, and has room for content. |
| [Progress · antd](../rhodist-pilot-ant-design/antd-components-progress-progress-progress.md) | antd | React | 80.5 | Both are progress bars. Both can carry a label, have a progress bar that can keep a value within limits and hold a value, and have room for content in a progress bar. | Only this one has a progress bar that can carry a label. Only Progress · antd has text that can carry a label and show content, and has text in a progress bar. |
| [WaProgressRing](awesome-me-webawesome-waprogressring.md) | @awesome.me/webawesome | Lit | 73.8 | Both are progress bars. Both have a progress bar that can carry a label, keep a value within limits and hold a value, and have room for content in a progress bar. | Only this one can appear only sometimes. Only WaProgressRing has a progress bar that can carry a description and show content, and has an icon in a progress bar. |
| [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) | @base-ui/react | React | 88.6 | Both are progress bars. Both have a progress bar that can carry a label, keep a value within limits and hold a value. | Only this one can appear only sometimes, and has room for content in a progress bar. Only ProgressRoot has a progress bar that can describe its value in words and show content. |
| [Progress · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-progress.md) | @spark-ui/components | React | 80.5 | Both are progress bars. Both have a progress bar that can carry a label, keep a value within limits and hold a value. | Only this one can appear only sometimes, and has room for content in a progress bar. Only Progress · @spark-ui/components has a progress bar that can describe its value in words and show content, and has room for content. |
| [ProgressIcon](../rhodist-pilot-ant-design/antd-progressicon.md) | antd | React | 79.2 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value. | Only this one can appear only sometimes, has a progress bar that can carry a label, and has room for content in a progress bar. Only ProgressIcon has a progress bar that can draw a picture, and has room for content. |
| [Progress · antd](../rhodist-pilot-ant-design/antd-components-spin-indicator-progress-progress.md) | antd | React | 67.3 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can keep a value within limits and hold a value. | Only this one has a progress bar that can carry a label, and has room for content in a progress bar. Only Progress · antd has a progress bar that can draw a picture, and has a progress bar in text and text. |
