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
rhodist version: source-253f0ffe9790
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

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className, style, classNames, styles, showSearch, tagRender, direction, autoFocus, autoComplete, placeholder, maxCount, title, tabIndex, notFoundContent, onClear, maxLength, showScrollBar, choiceTransitionName, mode, disabled, loading, open, defaultOpen, onPopupVisibleChange, getInputElement, getRawInputElement, maxTagTextLength, maxTagCount, maxTagPlaceholder, tokenSeparators, allowClear, prefix, suffixIcon, suffix, animation, transitionName, popupStyle, popupClassName, popupMatchSelectWidth, popupRender, popupAlign, placement, builtinPlacements, getPopupContainer, showAction, onBlur, onFocus, onKeyUp, onKeyDown, onMouseDown, onPopupScroll, onInputKeyDown, onMouseEnter, onMouseLeave, onClick, components, id, prefixCls, omitDomProps, displayValues, onDisplayValuesChange, onActiveValueChange, searchValue, autoClearSearchValue, OptionList. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 49 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 184.5 KB of code from outside its repository, mostly from @rc-component/trigger, @rc-component/util, @rc-component/motion. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 47.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### API Design

- **Input count.** The component takes 72 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: tagRender (slot), placeholder (slot), notFoundContent (slot), getInputElement (slot), getRawInputElement (slot), prefix (slot), clearIcon (slot), popupRender (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Complexity.** One function has 76 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 410 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 8 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `index.js:1`: '\_extends' is a function.
  - `index.js:33`: Variable 'tagRender' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:36`: Variable 'omitDomProps' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:60`: Variable 'activeDescendantId' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:63`: Variable 'autoClearSearchValue' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:206`: React Hook useEffect has missing dependencies: 'mode', 'multiple', and 'onInternalSearch'
  - `index.js:216`: React Hook useEffect has a missing dependency: 'triggerOpen'
  - `index.js:382`: Redundant double negation
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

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
    PaginationPage: [0.44, 0.62]
    PanelPicker: [0.43, 0.55]
    ColorPickerPanel: [0.43, 0.58]
    ComboboxChipRemove: [0.43, 0.89]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) | @rc-component/cascader | React | 70.3 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [GenericTreeSelect](../react-component-tree-select/rc-component-tree-select-generictreeselect.md) | @rc-component/tree-select | React | 68.5 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [SelectInput](rc-component-select-selectinput.md) | @rc-component/select | React | 74.3 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [TypedSelect](rc-component-select-typedselect.md) | @rc-component/select | React | 67.1 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [PaginationPage](../rhodist-pilot-bits-ui/bits-ui-paginationpage.md) | bits-ui | Svelte | 70.8 | Both have a button that can respond to keys, carry a label, show content and be pressed. | Only this one has a button that can take focus. Not found in this one: what it is for. |
| [PanelPicker](../rhodist-pilot-ant-design/antd-panelpicker.md) | antd | React | 66.6 | Both have a button that can respond to keys, take focus, carry a label and be pressed. | Only PanelPicker has a button that can be disabled. Not found in either: what it is for. |
| [ColorPickerPanel](../rhodist-pilot-ant-design/antd-colorpickerpanel.md) | antd | React | 68.6 | Both have a button that can respond to keys, take focus, carry a label and be pressed. | Only ColorPickerPanel has a button that can be disabled. Not found in either: what it is for. |
| [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md) | @base-ui/react | React | 87.2 | Both have a button that can respond to keys, take focus, show content and be pressed. | Only this one can appear only sometimes, and has a button that can carry a label. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
