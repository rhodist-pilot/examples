---
name: ScrollingList
repository: rhodist-pilot/spark-web
source: packages/components/src/scrolling-list/ScrollingList.tsx
framework: React
written or installed: written
owner: none
score: 84.36
findings:
  - edge case coverage
  - element access
  - example validity
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - small files
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ScrollingList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ScrollingList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ScrollingList"]{1.0000, 0.8393, 0.9028, 0.7000, 0.1667, 0.8347, 0.8819, 1.0000, 0.7778, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 8 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 595 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: scrollBehavior, children, className. _Effort: small._
- **Valid examples.** Fix the syntax errors in the code examples. Invalid examples waste the consumer's time and erode trust in the rest of the documentation. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ScrollingListContext"] --> c["ScrollingList"]
```

## Similarity

```mermaid
quadrantChart
    title ScrollingList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ScrollingList: [0.93, 0.50] radius: 8, color: #1a7f37
    FocusGuard: [0.34, 0.34]
    Form.Item: [0.31, 0.11]
    ItemHolder: [0.31, 0.10]
    SliderThumb: [0.30, 0.20]
    FormItemLabel: [0.28, 0.25]
    ComboboxInternalDismissButton: [0.27, 0.46]
    SliderImpl: [0.27, 0.23]
    VerticalSlider: [0.27, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) | @base-ui/react | React | 75.0 | Both can show content, and have text that can take focus. | Only this one has room for content. Only FocusGuard has text that can be hidden and show content. Not found in this one: what it is for. |
| [Form.Item](../rhodist-pilot-ant-design/antd-form-item.md) | antd | React | 60.9 | Both can show content, have text that can take focus, and have room for content. | Only Form.Item can appear only sometimes, and has text that can carry a label and show content. Not found in either: what it is for. |
| [ItemHolder](../rhodist-pilot-ant-design/antd-itemholder.md) | antd | React | 60.5 | Both can show content, have text that can take focus, and have room for content. | Only ItemHolder can appear only sometimes, and has text that can carry a label and show content. Not found in either: what it is for. |
| [SliderThumb](../rhodist-pilot-bits-ui/bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can show content, have text that can take focus, and have room for content. | Only SliderThumb can appear only sometimes, and has text that can respond to keys and show content. Not found in either: what it is for. |
| [FormItemLabel](../rhodist-pilot-ant-design/antd-formitemlabel.md) | antd | React | 69.6 | Both can show content, and have text that can take focus. | Only this one has room for content. Only FormItemLabel can appear only sometimes, and has text that can carry a label and show content. Not found in either: what it is for. |
| [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both can show content, and have text that can take focus. | Only this one has room for content. Only ComboboxInternalDismissButton has text that can carry a label, be pressed and show content. Not found in this one: what it is for. |
| [SliderImpl](../compose-material3/material3-sliderimpl.md) | material3 | Jetpack Compose | 68.0 | Both can take focus and show content. | Not found in either: what it is for. |
| [VerticalSlider](../compose-material3/material3-verticalslider.md) | material3 | Jetpack Compose | 80.2 | Both can take focus and show content. | Not found in either: what it is for. |
