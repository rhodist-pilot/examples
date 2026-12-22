---
name: Progress
repository: rhodist-pilot/ant-design
source: components/spin/Indicator/Progress.tsx
framework: React
written or installed: written
owner: none
score: 67.35
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - semantic elements
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Progress

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Progress
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Progress"]{0.8000, 1.0000, 0.7500, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, percent. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 27.7 KB of code from outside its repository, most of it from @rc-component/util, is-mobile, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CustomCircle"] --> c["Progress"]
  c --> u0["Looper"]
```

**Components built on Progress**

- [Looper](antd-looper.md)

## Similarity

```mermaid
quadrantChart
    title Progress
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Progress · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressIcon: [0.74, 0.70]
    Indicator: [0.70, 0.39]
    Looper: [0.70, 0.38]
    Progress · bits-ui: [0.54, 0.53]
    WaProgressBar: [0.52, 0.62]
    Progress · antd: [0.51, 0.72]
    InternalTable: [0.51, 0.56]
    Spin: [0.51, 0.80]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ProgressIcon](antd-progressicon.md) | antd | React | 79.2 | Both are progress bars. Both have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only this one can appear only sometimes, and has a progress bar in text and text. Only ProgressIcon has a progress bar and room for content. |
| [Indicator](antd-indicator.md) | antd | React | 61.0 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Not found in Indicator: what it is for. |
| [Looper](antd-looper.md) | antd | React | 60.2 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Not found in Looper: what it is for. |
| [Progress · bits-ui](../rhodist-pilot-bits-ui/bits-ui-progress.md) | bits-ui | Svelte | 69.0 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can keep a value within limits and hold a value. | Only this one has a progress bar that can draw a picture, and has a progress bar in text and text. Only Progress · bits-ui has a progress bar that can show content, and has room for content in a progress bar. |
| [WaProgressBar](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressbar.md) | @awesome.me/webawesome | Lit | 74.5 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can keep a value within limits and hold a value. | Only this one has a progress bar that can draw a picture, and has a progress bar in text and text. Only WaProgressBar has a progress bar that can carry a label, and has room for content in a progress bar. |
| [Progress · antd](antd-components-progress-progress-progress.md) | antd | React | 80.5 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can keep a value within limits and hold a value. | Only this one has a progress bar that can draw a picture, and has a progress bar in text and text. Only Progress · antd has text that can carry a label and show content, and has text in a progress bar. |
| [InternalTable](antd-internaltable.md) | antd | React | 70.7 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only InternalTable can show that it is busy and announce changes. Not found in InternalTable: what it is for. |
| [Spin](antd-spin.md) | antd | React | 85.6 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only Spin can show that it is busy and announce changes. Not found in Spin: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
