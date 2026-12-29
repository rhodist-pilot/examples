---
name: ProgressIcon
repository: rhodist-pilot/ant-design
source: components/steps/ProgressIcon.tsx
framework: React
written or installed: written
owner: none
score: 79.2
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - semantic elements
  - style overrides
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ProgressIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ProgressIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ProgressIcon"]{0.8000, 1.0000, 0.7500, 0.2143, 0.8000, 0.5000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, rootPrefixCls, percent. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 173.6 KB of code from outside its repository, mostly from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 32.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 6.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ProgressIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ProgressIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    Progress · antd: [0.74, 0.30]
    Progress · bits-ui: [0.59, 0.33]
    Indicator: [0.58, 0.20]
    Looper: [0.58, 0.18]
    WaProgressBar: [0.55, 0.42]
    Progress · radix-ui/react-progress: [0.53, 0.54]
    CommandLoading: [0.52, 0.31]
    Progress · antd: [0.52, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Progress · antd](antd-components-spin-indicator-progress-progress.md) | antd | React | 67.3 | Both are progress bars. Both have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only this one has a progress bar and room for content. Only Progress · antd can appear only sometimes, and has a progress bar in text and text. |
| [Progress · bits-ui](../rhodist-pilot-bits-ui/bits-ui-progress.md) | bits-ui | Svelte | 69.0 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value, and have room for content. | Only this one has a progress bar that can draw a picture. Only Progress · bits-ui can appear only sometimes, has a progress bar that can show content, and has room for content in a progress bar. |
| [Indicator](antd-indicator.md) | antd | React | 61.0 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only this one has a progress bar and room for content. Only Indicator can appear only sometimes, and has a progress bar in text. Not found in Indicator: what it is for. |
| [Looper](antd-looper.md) | antd | React | 60.2 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only this one has a progress bar and room for content. Only Looper can appear only sometimes, and has a progress bar in text. Not found in Looper: what it is for. |
| [WaProgressBar](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressbar.md) | @awesome.me/webawesome | Lit | 74.5 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value. | Only this one has a progress bar that can draw a picture, and has room for content. Only WaProgressBar can appear only sometimes, has a progress bar that can carry a label, and has room for content in a progress bar. |
| [Progress · @radix-ui/react-progress](../rhodist-pilot-primitives/radix-ui-react-progress-progress.md) | @radix-ui/react-progress | React | 81.7 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value. | Only this one has a progress bar that can draw a picture, and has room for content. Only Progress · @radix-ui/react-progress has a progress bar that can describe its value in words and show content. |
| [CommandLoading](../rhodist-pilot-bits-ui/bits-ui-commandloading.md) | bits-ui | Svelte | 67.6 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value, and have room for content. | Only this one has a progress bar that can draw a picture. Only CommandLoading has a progress bar that can show content and carry a label, and has room for content in a progress bar. |
| [Progress · antd](antd-components-progress-progress-progress.md) | antd | React | 80.5 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value. | Only this one has a progress bar that can draw a picture, and has room for content. Only Progress · antd has text that can carry a label and show content, and has text in a progress bar. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
