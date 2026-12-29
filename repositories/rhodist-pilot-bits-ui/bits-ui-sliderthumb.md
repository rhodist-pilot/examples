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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: children, child, ref, id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
