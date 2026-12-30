---
name: Progress
repository: rhodist-pilot/primitives
source: packages/react/progress/src/progress.tsx
framework: React
written or installed: written
owner: none
score: 81.68
findings:
  - component description
  - edge case coverage
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - Progress · @spark-ui/components
  - ProgressRoot
component version: 1.2.1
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
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Progress"]{1.0000, 1.0000, 0.9000, 0.0714, 0.7000, 1.0000, 0.9875, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, max, getValueLabel, \_\_scopeProgress. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.div"] --> c["Progress"]
```

## Similarity

```mermaid
quadrantChart
    title Progress
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Progress · radix-ui/react-progress: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressRoot: [0.78, 0.62]
    Progress · spark-ui/components: [0.75, 0.48]
    Progress · bits-ui: [0.63, 0.29]
    CommandLoading: [0.56, 0.27]
    ProgressIcon: [0.53, 0.46]
    A11yProgress: [0.51, 0.13]
    WaProgressBar: [0.49, 0.38]
    WaProgressRing: [0.48, 0.37]
```

The most similar is ProgressRoot. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) | @base-ui/react | React | 88.6 | Both are progress bars. Both have a progress bar that can describe its value in words, show content, keep a value within limits and hold a value. | Only ProgressRoot has a progress bar that can carry a label. |
| [Progress · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-progress.md) | @spark-ui/components | React | 80.5 | Both are progress bars. Both have a progress bar that can describe its value in words, show content, keep a value within limits and hold a value. | Only Progress · @spark-ui/components has a progress bar that can carry a label, and has room for content. |
| [Progress · bits-ui](../rhodist-pilot-bits-ui/bits-ui-progress.md) | bits-ui | Svelte | 69.0 | Both are progress bars. Both have a progress bar that can show content, keep a value within limits and hold a value. | Only this one has a progress bar that can describe its value in words. Only Progress · bits-ui can appear only sometimes, and has room for content in a progress bar and room for content. |
| [CommandLoading](../rhodist-pilot-bits-ui/bits-ui-commandloading.md) | bits-ui | Svelte | 67.6 | Both are progress bars. Both have a progress bar that can show content, keep a value within limits and hold a value. | Only this one has a progress bar that can describe its value in words. Only CommandLoading can appear only sometimes, has a progress bar that can carry a label, and has room for content in a progress bar. |
| [ProgressIcon](../rhodist-pilot-ant-design/antd-progressicon.md) | antd | React | 79.2 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value. | Only this one has a progress bar that can describe its value in words and show content. Only ProgressIcon has a progress bar that can draw a picture, and has room for content. |
| [A11yProgress](../rhodist-pilot-spark-web/spark-a11yprogress.md) | spark | React | 59.7 | Both have a progress bar that can describe its value in words, show content, keep a value within limits and hold a value. | This one is a progress bar and A11yProgress is a region. Only A11yProgress has a progress bar that can carry a label, and has a progress bar in a region and room for content in a region. |
| [WaProgressBar](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressbar.md) | @awesome.me/webawesome | Lit | 74.5 | Both are progress bars. Both can show content, and have a progress bar that can keep a value within limits and hold a value. | Only this one has a progress bar that can describe its value in words and show content. Only WaProgressBar can appear only sometimes, has a progress bar that can carry a label, and has room for content in a progress bar. |
| [WaProgressRing](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressring.md) | @awesome.me/webawesome | Lit | 73.8 | Both are progress bars. Both have a progress bar that can show content, keep a value within limits and hold a value. | Only this one has a progress bar that can describe its value in words. Only WaProgressRing has a progress bar that can carry a description and carry a label, and has an icon in a progress bar. |
