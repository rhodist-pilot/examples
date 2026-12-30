---
name: Progress
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/progress/components/progress.svelte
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
very similar components:
  - CommandLoading
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Progress

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Progress
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Progress"]{0.7500, 1.0000, 0.7619, 0.1939, 0.0000, 0.7857, 0.9167, 1.0000, 0.5714, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: child, children, id, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 27.7 KB of code from outside its repository, mostly from svelte-toolbelt, inline-style-parser, style-to-object. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Progress
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Progress · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    CommandLoading: [0.75, 0.48]
    Progress · radix-ui/react-progress: [0.63, 0.71]
    WaProgressBar: [0.62, 0.59]
    ProgressIcon: [0.59, 0.67]
    Progress · spark-ui/components: [0.57, 0.69]
    Progress · antd: [0.57, 0.69]
    WaProgressRing: [0.57, 0.58]
    ProgressRoot: [0.56, 0.83]
```

The most similar is CommandLoading. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CommandLoading](bits-ui-commandloading.md) | bits-ui | Svelte | 67.6 | Both are progress bars. Both have a progress bar that can show content, keep a value within limits and hold a value, and have room for content in a progress bar. | Only CommandLoading has a progress bar that can carry a label. |
| [Progress · @radix-ui/react-progress](../rhodist-pilot-primitives/radix-ui-react-progress-progress.md) | @radix-ui/react-progress | React | 81.7 | Both are progress bars. Both have a progress bar that can show content, keep a value within limits and hold a value. | Only this one can appear only sometimes, and has room for content in a progress bar and room for content. Only Progress · @radix-ui/react-progress has a progress bar that can describe its value in words. |
| [WaProgressBar](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressbar.md) | @awesome.me/webawesome | Lit | 74.5 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value, and have room for content in a progress bar. | Only this one has a progress bar that can show content, and has room for content. Only WaProgressBar has a progress bar that can carry a label. |
| [ProgressIcon](../rhodist-pilot-ant-design/antd-progressicon.md) | antd | React | 79.2 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value, and have room for content. | Only this one can appear only sometimes, has a progress bar that can show content, and has room for content in a progress bar. Only ProgressIcon has a progress bar that can draw a picture. |
| [Progress · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-progress.md) | @spark-ui/components | React | 80.5 | Both are progress bars. Both have a progress bar that can show content, keep a value within limits and hold a value. | Only this one can appear only sometimes, and has room for content in a progress bar. Only Progress · @spark-ui/components has a progress bar that can describe its value in words and carry a label. |
| [Progress · antd](../rhodist-pilot-ant-design/antd-components-progress-progress-progress.md) | antd | React | 80.5 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value, and have room for content in a progress bar. | Only this one has a progress bar that can show content, and has room for content. Only Progress · antd has text that can carry a label and show content, and has text in a progress bar. |
| [WaProgressRing](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressring.md) | @awesome.me/webawesome | Lit | 73.8 | Both are progress bars. Both have a progress bar that can show content, keep a value within limits and hold a value, and have room for content in a progress bar. | Only this one can appear only sometimes, and has room for content. Only WaProgressRing has a progress bar that can carry a description and carry a label, and has an icon in a progress bar. |
| [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) | @base-ui/react | React | 88.6 | Both are progress bars. Both have a progress bar that can show content, keep a value within limits and hold a value. | Only this one can appear only sometimes, and has room for content in a progress bar and room for content. Only ProgressRoot has a progress bar that can describe its value in words and carry a label. |
