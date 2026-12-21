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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, rootPrefixCls, percent. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 173.6 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 32885 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 6048 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._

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
    Progress · radix-ui/react-progress: [0.53, 0.53]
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
| [Progress · @radix-ui/react-progress](../rhodist-pilot-primitives/radix-ui-react-progress-progress.md) | @radix-ui/react-progress | React | 80.8 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value. | Only this one has a progress bar that can draw a picture, and has room for content. Only Progress · @radix-ui/react-progress has a progress bar that can describe its value in words and show content. |
| [CommandLoading](../rhodist-pilot-bits-ui/bits-ui-commandloading.md) | bits-ui | Svelte | 67.6 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value, and have room for content. | Only this one has a progress bar that can draw a picture. Only CommandLoading has a progress bar that can show content and carry a label, and has room for content in a progress bar. |
| [Progress · antd](antd-components-progress-progress-progress.md) | antd | React | 80.5 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value. | Only this one has a progress bar that can draw a picture, and has room for content. Only Progress · antd has text that can carry a label and show content, and has text in a progress bar. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
