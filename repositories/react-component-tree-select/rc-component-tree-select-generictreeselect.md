---
name: GenericTreeSelect
repository: react-component/tree-select
source: es/TreeSelect.js
framework: React
written or installed: installed
author: smith3816@gmail.com
score: 68.49
findings:
  - component description
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - required input defaults
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.19.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# GenericTreeSelect

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title GenericTreeSelect
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["GenericTreeSelect"]{1.0000, 0.7326, 0.0000, 0.5952, 0.7153, 1.0000, 0.2361, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: TreeNode, SHOW\_ALL, SHOW\_PARENT, SHOW\_CHILD, id, prefixCls, value, defaultValue, onChange, onSelect, onDeselect, showSearch, searchValue, inputValue, onSearch, autoClearSearchValue, filterTreeNode, treeNodeFilterProp, showCheckedStrategy, treeNodeLabelProp, multiple, treeCheckable, treeCheckStrictly, labelInValue, maxCount, fieldNames, treeDataSimpleMode, treeData, children, loadData, treeLoadedKeys, onTreeLoad, treeDefaultExpandAll, treeExpandedKeys, treeDefaultExpandedKeys, onTreeExpand, treeExpandAction, virtual, listHeight, listItemHeight, listItemScrollOffset, onPopupVisibleChange, popupMatchSelectWidth, treeLine, treeIcon, showTreeIcon, switcherIcon, treeMotion, treeTitleRender, onPopupScroll, classNames, styles. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: TreeNode, SHOW\_ALL, SHOW\_PARENT, SHOW\_CHILD. Show a fallback when one is missing, or declare its type. _Effort: medium._
- **Optional inputs left out.** The component uses 31 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 442.1 KB of code from outside its repository, mostly from @rc-component/select, @rc-component/tree, @rc-component/trigger. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 38.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 62 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 425 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `TreeSelect.js:1`: '\_extends' is a function.
  - `TreeSelect.js:217`: React Hook useCallback has a missing dependency: 'treeTitleRender'
  - `TreeSelect.js:417`: React Hook useCallback has unnecessary dependency: maxCount
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 52 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BaseSelect"] --> c["GenericTreeSelect"]
  p1["LegacyContext.Provider"] --> c
  p2["TreeSelectContext.Provider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title GenericTreeSelect
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    GenericTreeSelect: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseSelect: [0.48, 0.42]
    Cascader: [0.48, 0.53]
    SelectInput: [0.48, 0.60]
    TypedSelect: [0.48, 0.48]
    PaginationPage: [0.44, 0.49]
    PanelPicker: [0.43, 0.47]
    ColorPickerPanel: [0.43, 0.50]
    ComboboxChipRemove: [0.43, 0.81]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseSelect](../react-component-select/rc-component-select-baseselect.md) | @rc-component/select | React | 63.6 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) | @rc-component/cascader | React | 70.3 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [SelectInput](../react-component-select/rc-component-select-selectinput.md) | @rc-component/select | React | 74.3 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [TypedSelect](../react-component-select/rc-component-select-typedselect.md) | @rc-component/select | React | 67.1 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [PaginationPage](../rhodist-pilot-bits-ui/bits-ui-paginationpage.md) | bits-ui | Svelte | 68.0 | Both have a button that can respond to keys, carry a label, show content and be pressed. | Only this one has a button that can take focus. Not found in this one: what it is for. |
| [PanelPicker](../rhodist-pilot-ant-design/antd-panelpicker.md) | antd | React | 66.6 | Both have a button that can respond to keys, take focus, carry a label and be pressed. | Only PanelPicker has a button that can be disabled. Not found in either: what it is for. |
| [ColorPickerPanel](../rhodist-pilot-ant-design/antd-colorpickerpanel.md) | antd | React | 68.6 | Both have a button that can respond to keys, take focus, carry a label and be pressed. | Only ColorPickerPanel has a button that can be disabled. Not found in either: what it is for. |
| [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md) | @base-ui/react | React | 87.2 | Both have a button that can respond to keys, take focus, show content and be pressed. | Only this one can appear only sometimes, and has a button that can carry a label. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
