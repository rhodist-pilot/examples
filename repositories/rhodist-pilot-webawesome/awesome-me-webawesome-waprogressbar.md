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
rhodist version: source-104857db1256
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

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 22.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 5.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: label. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
