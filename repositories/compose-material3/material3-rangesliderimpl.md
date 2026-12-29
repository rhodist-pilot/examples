---
name: RangeSliderImpl
repository: compose/material3
source: commonMain/androidx/compose/material3/Slider.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 68
findings:
  - component description
  - few runtime dependencies
  - input documentation
  - input naming
  - loading state handling
  - no dead code
  - simple functions
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# RangeSliderImpl

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RangeSliderImpl
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["RangeSliderImpl"]{1.0000, 0.8000, 0.0000, 0.4286, 0.4500, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, state, enabled, startInteractionSource, endInteractionSource, startThumb, endThumb, track. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Complexity.** One function has 65 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 2361 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unused code.** The component contains 4 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: startThumb (slot), endThumb (slot), track (slot). Rename them to match. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title RangeSliderImpl
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RangeSliderImpl: [0.93, 0.50] radius: 8, color: #1a7f37
    Form.Item: [0.27, 0.38]
    ItemHolder: [0.27, 0.37]
    FormItemLabel: [0.23, 0.53]
    NzSegmented: [0.23, 0.62]
    CopyBtn: [0.22, 0.50]
    Think: [0.20, 0.49]
    TabsContent: [0.19, 0.53]
    ScrollingList: [0.19, 0.77]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Form.Item](../rhodist-pilot-ant-design/antd-form-item.md) | antd | React | 60.9 | Both can take focus, carry a label and show content, and have room for content. | Only Form.Item can appear only sometimes. Not found in either: what it is for. |
| [ItemHolder](../rhodist-pilot-ant-design/antd-itemholder.md) | antd | React | 60.5 | Both can take focus, carry a label and show content, and have room for content. | Only ItemHolder can appear only sometimes. Not found in either: what it is for. |
| [FormItemLabel](../rhodist-pilot-ant-design/antd-formitemlabel.md) | antd | React | 69.6 | Both can take focus, carry a label and show content. | Only this one has room for content. Only FormItemLabel can appear only sometimes. Not found in either: what it is for. |
| [NzSegmented](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsegmented.md) | ng-zorro-antd | Angular | 75.1 | Both can take focus, carry a label and show content. | Only this one has room for content. Only NzSegmented can appear only sometimes. Not found in this one: what it is for. |
| [CopyBtn](../rhodist-pilot-ant-design/antd-copybtn.md) | antd | React | 68.1 | Both can take focus, carry a label and show content, and have room for content. | Only CopyBtn can appear only sometimes, and has a button that can be pressed. Not found in this one: what it is for. |
| [Think](../ant-design-x/ant-design-x-think.md) | @ant-design/x | React | 67.3 | Both can take focus, carry a label and show content, and have room for content. | Only Think can appear only sometimes, and has an image that can be pressed. Not found in either: what it is for. |
| [TabsContent](../rhodist-pilot-bits-ui/bits-ui-tabscontent.md) | bits-ui | Svelte | 69.7 | Both can take focus, carry a label and show content, and have room for content. | Only TabsContent can appear only sometimes, and has a tab panel that can be hidden. Not found in this one: what it is for. |
| [ScrollingList](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist.md) | @spark-ui/components | React | 84.4 | Both can take focus and show content, and have room for content. | Only this one can carry a label. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
