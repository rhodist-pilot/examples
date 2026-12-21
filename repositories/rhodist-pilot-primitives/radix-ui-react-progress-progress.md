---
name: Progress
repository: rhodist-pilot/primitives
source: packages/react/progress/src/progress.tsx
framework: React
written or installed: written
owner: none
score: 80.85
findings:
  - component description
  - composed content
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
rhodist version: source-42e1f44fabbe
---

# Progress

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Progress
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Progress"]{1.0000, 1.0000, 0.9000, 0.0714, 0.7000, 1.0000, 0.9875, 1.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, max, getValueLabel, \_\_scopeProgress. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
    ProgressRoot: [0.78, 0.63]
    Progress · spark-ui/components: [0.75, 0.49]
    Progress · bits-ui: [0.63, 0.30]
    CommandLoading: [0.56, 0.28]
    ProgressIcon: [0.53, 0.47]
    A11yProgress: [0.51, 0.15]
    WaProgressBar: [0.49, 0.39]
    WaProgressRing: [0.48, 0.38]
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
