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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: child, children, id, ref. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 27.7 KB of code from outside its repository, most of it from svelte-toolbelt, inline-style-parser, style-to-object. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
