---
name: SliderThumb
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/slider/components/slider-thumb.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 66.58
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SliderThumb

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SliderThumb
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SliderThumb"]{1.0000, 0.7333, 0.1667, 0.0000, 0.7857, 0.9167, 1.0000, 0.4000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, child, ref, id. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.1 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title SliderThumb
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SliderThumb: [0.93, 0.50] radius: 8, color: #1a7f37
    RovingFocusGroupItem: [0.44, 0.48]
    CollapsePanel: [0.44, 0.57]
    Form.Item: [0.35, 0.40]
    ItemHolder: [0.35, 0.40]
    NzSlider: [0.34, 0.42]
    FormItemLabel: [0.33, 0.55]
    ToolbarButton: [0.32, 0.66]
    ScrollingList: [0.30, 0.80]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RovingFocusGroupItem](../rhodist-pilot-primitives/radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both can appear only sometimes, and have text that can respond to keys, take focus and show content. | Only this one has room for content. Only RovingFocusGroupItem has text that can react to focus and be pressed. Not found in either: what it is for. |
| [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) | @rc-component/collapse | React | 70.7 | Both can appear only sometimes, and have text that can respond to keys, take focus and show content. | Only CollapsePanel has text that can be pressed. Not found in either: what it is for. |
| [Form.Item](../rhodist-pilot-ant-design/antd-form-item.md) | antd | React | 60.9 | Both can appear only sometimes, have text that can take focus and show content, and have room for content in text. | Only this one has text that can respond to keys. Only Form.Item has text that can carry a label. Not found in either: what it is for. |
| [ItemHolder](../rhodist-pilot-ant-design/antd-itemholder.md) | antd | React | 60.5 | Both can appear only sometimes, have text that can take focus and show content, and have room for content in text. | Only this one has text that can respond to keys. Only ItemHolder has text that can carry a label. Not found in either: what it is for. |
| [NzSlider](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzslider.md) | ng-zorro-antd | Angular | 61.6 | Both can respond to keys, take focus and appear only sometimes, and have text that can show content. | Only NzSlider can react to hover. Not found in either: what it is for. |
| [FormItemLabel](../rhodist-pilot-ant-design/antd-formitemlabel.md) | antd | React | 69.6 | Both can appear only sometimes, have text that can take focus and show content, and have room for content in text. | Only this one has text that can respond to keys, and has room for content. Only FormItemLabel has text that can carry a label. Not found in either: what it is for. |
| [ToolbarButton](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbarbutton.md) | @radix-ui/react-toolbar | React | 76.3 | Both can appear only sometimes, and have text that can respond to keys, take focus and show content. | Only this one has room for content in text and room for content. Only ToolbarButton has text that can react to focus and be pressed, and has a button that can show content. Not found in this one: what it is for. |
| [ScrollingList](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist.md) | @spark-ui/components | React | 84.4 | Both can show content, have text that can take focus, and have room for content. | Only this one can appear only sometimes, and has text that can respond to keys and show content. Not found in either: what it is for. |
