---
name: WaProgressRing
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/progress-ring/progress-ring.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 73.75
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
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# WaProgressRing

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaProgressRing
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaProgressRing"]{0.6667, 1.0000, 0.8000, 0.2857, 0.7000, 0.1667, 0.9167, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 22.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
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
    title WaProgressRing
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaProgressRing: [0.93, 0.50] radius: 8, color: #1a7f37
    CommandLoading: [0.67, 0.40]
    WaProgressBar: [0.60, 0.51]
    Progress · bits-ui: [0.57, 0.42]
    ProgressRoot: [0.57, 0.75]
    Progress · spark-ui/components: [0.56, 0.61]
    Progress · radix-ui/react-progress: [0.48, 0.63]
    Progress · antd: [0.46, 0.61]
    ProgressIcon: [0.43, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CommandLoading](../rhodist-pilot-bits-ui/bits-ui-commandloading.md) | bits-ui | Svelte | 67.6 | Both are progress bars. Both have a progress bar that can show content, carry a label, keep a value within limits and hold a value. | Only this one has a progress bar that can carry a description, and has an icon in a progress bar. Only CommandLoading can appear only sometimes, and has room for content. |
| [WaProgressBar](awesome-me-webawesome-waprogressbar.md) | @awesome.me/webawesome | Lit | 74.5 | Both are progress bars. Both have a progress bar that can carry a label, keep a value within limits and hold a value, and have room for content in a progress bar. | Only this one has a progress bar that can carry a description and show content, and has an icon in a progress bar. Only WaProgressBar can appear only sometimes. |
| [Progress · bits-ui](../rhodist-pilot-bits-ui/bits-ui-progress.md) | bits-ui | Svelte | 69.0 | Both are progress bars. Both have a progress bar that can show content, keep a value within limits and hold a value, and have room for content in a progress bar. | Only this one has a progress bar that can carry a description and carry a label, and has an icon in a progress bar. Only Progress · bits-ui can appear only sometimes, and has room for content. |
| [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) | @base-ui/react | React | 88.6 | Both are progress bars. Both have a progress bar that can show content, carry a label, keep a value within limits and hold a value. | Only this one has a progress bar that can carry a description, and has an icon in a progress bar and room for content in a progress bar. Only ProgressRoot has a progress bar that can describe its value in words. |
| [Progress · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-progress.md) | @spark-ui/components | React | 80.5 | Both are progress bars. Both have a progress bar that can show content, carry a label, keep a value within limits and hold a value. | Only this one has a progress bar that can carry a description, and has an icon in a progress bar and room for content in a progress bar. Only Progress · @spark-ui/components has a progress bar that can describe its value in words, and has room for content. |
| [Progress · @radix-ui/react-progress](../rhodist-pilot-primitives/radix-ui-react-progress-progress.md) | @radix-ui/react-progress | React | 81.7 | Both are progress bars. Both have a progress bar that can show content, keep a value within limits and hold a value. | Only this one has a progress bar that can carry a description and carry a label, and has an icon in a progress bar. Only Progress · @radix-ui/react-progress has a progress bar that can describe its value in words. |
| [Progress · antd](../rhodist-pilot-ant-design/antd-components-progress-progress-progress.md) | antd | React | 80.5 | Both are progress bars. Both can carry a label, have a progress bar that can keep a value within limits and hold a value, and have room for content in a progress bar. | Only this one has a progress bar that can carry a description, show content and carry a label. Only Progress · antd has text that can carry a label and show content, and has text in a progress bar. |
| [ProgressIcon](../rhodist-pilot-ant-design/antd-progressicon.md) | antd | React | 79.2 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value. | Only this one has a progress bar that can carry a description, show content and carry a label. Only ProgressIcon has a progress bar that can draw a picture, and has room for content. |
