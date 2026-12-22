---
name: Cascader
repository: react-component/cascader
source: es/Cascader.js
framework: React
written or installed: installed
author: afc163@gmail.com
score: 70.35
findings:
  - component description
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - required input defaults
  - simple functions
  - tree shakability
very similar components: none
component version: 1.26.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Cascader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Cascader
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["Cascader"]{1.0000, 0.7354, 0.0000, 0.5952, 0.8875, 1.0000, 0.2000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: displayName, SHOW\_PARENT, SHOW\_CHILD, Panel, id, prefixCls, fieldNames, defaultValue, value, changeOnSelect, onChange, displayRender, checkable, checkStrictly, showSearch, expandTrigger, options, popupPrefixCls, loadData, open, popupClassName, popupMenuColumnStyle, popupStyle, classNames, styles, placement, onPopupVisibleChange, expandIcon, loadingIcon, children, popupMatchSelectWidth, showCheckedStrategy, optionRender. _Effort: small._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'SHOW\_PARENT', 'SHOW\_CHILD', 'Panel', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 21 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 441.7 KB of code from outside its repository, most of it from @rc-component/select, @rc-component/tree, @rc-component/trigger. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 42469 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 33 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 19. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `Cascader.js:1`: '\_extends' is a function.

### Impact

```mermaid
flowchart LR
  p0["BaseSelect"] --> c["Cascader"]
  p1["CascaderContext.Provider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Cascader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Cascader: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseSelect: [0.48, 0.39]
    GenericTreeSelect: [0.48, 0.47]
    SelectInput: [0.48, 0.57]
    TypedSelect: [0.48, 0.45]
    PaginationPage: [0.44, 0.46]
    PanelPicker: [0.43, 0.44]
    ColorPickerPanel: [0.43, 0.47]
    ComboboxChipRemove: [0.43, 0.78]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseSelect](../react-component-select/rc-component-select-baseselect.md) | @rc-component/select | React | 63.6 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [GenericTreeSelect](../react-component-tree-select/rc-component-tree-select-generictreeselect.md) | @rc-component/tree-select | React | 68.5 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [SelectInput](../react-component-select/rc-component-select-selectinput.md) | @rc-component/select | React | 74.3 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [TypedSelect](../react-component-select/rc-component-select-typedselect.md) | @rc-component/select | React | 67.1 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [PaginationPage](../rhodist-pilot-bits-ui/bits-ui-paginationpage.md) | bits-ui | Svelte | 68.0 | Both have a button that can respond to keys, carry a label, show content and be pressed. | Only this one has a button that can take focus. Not found in this one: what it is for. |
| [PanelPicker](../rhodist-pilot-ant-design/antd-panelpicker.md) | antd | React | 66.6 | Both have a button that can respond to keys, take focus, carry a label and be pressed. | Only PanelPicker has a button that can be disabled. Not found in either: what it is for. |
| [ColorPickerPanel](../rhodist-pilot-ant-design/antd-colorpickerpanel.md) | antd | React | 68.6 | Both have a button that can respond to keys, take focus, carry a label and be pressed. | Only ColorPickerPanel has a button that can be disabled. Not found in either: what it is for. |
| [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md) | @base-ui/react | React | 87.2 | Both have a button that can respond to keys, take focus, show content and be pressed. | Only this one can appear only sometimes, and has a button that can carry a label. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
