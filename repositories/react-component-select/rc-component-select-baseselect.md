---
name: BaseSelect
repository: react-component/select
source: es/BaseSelect/index.js
framework: React
written or installed: installed
owner: none
score: 63.57
findings:
  - component description
  - controlled uncontrolled support
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - ssr compatibility
  - tree shakability
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# BaseSelect

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BaseSelect
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["BaseSelect"]{1.0000, 0.6518, 0.0555, 0.5238, 0.7195, 1.0000, 0.0000, 0.3672, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility. Could not be checked: Testing.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, style, classNames, styles, showSearch, tagRender, direction, autoFocus, autoComplete, placeholder, maxCount, title, tabIndex, notFoundContent, onClear, maxLength, showScrollBar, choiceTransitionName, mode, disabled, loading, open, defaultOpen, onPopupVisibleChange, getInputElement, getRawInputElement, maxTagTextLength, maxTagCount, maxTagPlaceholder, tokenSeparators, allowClear, prefix, suffixIcon, suffix, animation, transitionName, popupStyle, popupClassName, popupMatchSelectWidth, popupRender, popupAlign, placement, builtinPlacements, getPopupContainer, showAction, onBlur, onFocus, onKeyUp, onKeyDown, onMouseDown, onPopupScroll, onInputKeyDown, onMouseEnter, onMouseLeave, onClick, components, id, prefixCls, omitDomProps, displayValues, onDisplayValuesChange, onActiveValueChange, searchValue, autoClearSearchValue, OptionList. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 49 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 184.5 KB of code from outside its repository, most of it from @rc-component/trigger, @rc-component/util, @rc-component/motion. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 47118 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### API Design

- **Input count.** The component takes 72 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: tagRender (slot), placeholder (slot), notFoundContent (slot), getInputElement (slot), getRawInputElement (slot), prefix (slot), clearIcon (slot), popupRender (slot). _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 76. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 410 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 8 errors. This does not affect the score. _Effort: medium._
  - `index.js:1`: '\_extends' is a function.
  - `index.js:33`: Variable 'tagRender' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:36`: Variable 'omitDomProps' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:60`: Variable 'activeDescendantId' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:63`: Variable 'autoClearSearchValue' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:206`: React Hook useEffect has missing dependencies: 'mode', 'multiple', and 'onInternalSearch'
  - `index.js:216`: React Hook useEffect has a missing dependency: 'triggerOpen'
  - `index.js:382`: Redundant double negation
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BaseSelectContext.Provider"] --> c["BaseSelect"]
  p1["Polite"] --> c
  p2["SelectInput"] --> c
  p3["SelectTrigger"] --> c
  c --> u0["Cascader"]
  c --> u1["GenericTreeSelect"]
  c --> u2["TypedSelect"]
```

**Components built on BaseSelect**

- [Cascader](../react-component-cascader/rc-component-cascader-cascader.md)
- [GenericTreeSelect](../react-component-tree-select/rc-component-tree-select-generictreeselect.md)
- [TypedSelect](rc-component-select-typedselect.md)

## Similarity

```mermaid
quadrantChart
    title BaseSelect
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BaseSelect: [0.93, 0.50] radius: 8, color: #1a7f37
    Cascader: [0.48, 0.61]
    GenericTreeSelect: [0.48, 0.58]
    SelectInput: [0.48, 0.68]
    TypedSelect: [0.48, 0.56]
    PaginationPage: [0.44, 0.57]
    PanelPicker: [0.43, 0.55]
    ColorPickerPanel: [0.43, 0.58]
    ComboboxChipRemove: [0.43, 0.87]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) | @rc-component/cascader | React | 70.3 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [GenericTreeSelect](../react-component-tree-select/rc-component-tree-select-generictreeselect.md) | @rc-component/tree-select | React | 68.5 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [SelectInput](rc-component-select-selectinput.md) | @rc-component/select | React | 74.3 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [TypedSelect](rc-component-select-typedselect.md) | @rc-component/select | React | 67.1 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [PaginationPage](../rhodist-pilot-bits-ui/bits-ui-paginationpage.md) | bits-ui | Svelte | 68.0 | Both have a button that can respond to keys, carry a label, show content and be pressed. | Only this one has a button that can take focus. Not found in this one: what it is for. |
| [PanelPicker](../rhodist-pilot-ant-design/antd-panelpicker.md) | antd | React | 66.6 | Both have a button that can respond to keys, take focus, carry a label and be pressed. | Only PanelPicker has a button that can be disabled. Not found in either: what it is for. |
| [ColorPickerPanel](../rhodist-pilot-ant-design/antd-colorpickerpanel.md) | antd | React | 68.6 | Both have a button that can respond to keys, take focus, carry a label and be pressed. | Only ColorPickerPanel has a button that can be disabled. Not found in either: what it is for. |
| [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md) | @base-ui/react | React | 85.7 | Both have a button that can respond to keys, take focus, show content and be pressed. | Only this one can appear only sometimes, and has a button that can carry a label. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
