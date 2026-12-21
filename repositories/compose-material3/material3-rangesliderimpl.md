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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, state, enabled, startInteractionSource, endInteractionSource, startThumb, endThumb, track. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 65. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 2361 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Dead code.** Remove the 4 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: startThumb (slot), endThumb (slot), track (slot). _Effort: large._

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

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
