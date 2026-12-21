---
name: SelectInput
repository: react-component/select
source: es/SelectInput/index.js
framework: React
written or installed: installed
owner: none
score: 74.25
findings:
  - component description
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
  - tree shakability
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SelectInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SelectInput"]{1.0000, 1.0000, 0.6667, 0.0190, 0.5238, 0.7500, 1.0000, 0.8000, 0.2871, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, prefix, suffix, clearIcon, clearLabel, clearTabIndex, removeIcon, multiple, displayValues, placeholder, searchValue, activeValue, mode, autoClearSearchValue, onSearch, onSearchSubmit, onInputBlur, onClearMouseDown, onInputKeyDown, onSelectorRemove, maxLength, autoFocus, autoComplete, className, style, focused, components, children, onMouseDown. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 25 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 71.9 KB of code from outside its repository, most of it from @rc-component/util, @rc-component/overflow, react-is. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 30 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: prefix (slot), suffix (slot), clearIcon (slot), placeholder (slot). _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 37. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 11 errors. This does not affect the score. _Effort: medium._

  <details>
  <summary>All 11</summary>

  - `index.js:1`: '\_extends' is a function.
  - `index.js:26`: Variable 'displayValues' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:27`: Variable 'placeholder' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:30`: Variable 'searchValue' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:31`: Variable 'onSearch' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:32`: Variable 'onSearchSubmit' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:33`: Variable 'onInputBlur' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:35`: Variable 'maxLength' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:36`: Variable 'autoFocus' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:41`: Variable 'onSelectorRemove' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:43`: Variable 'tokenWithEnter' is declared but never used. Unused variables should start with a '\_'.

  </details>

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Affix"] --> c["SelectInput"]
  p1["SelectContent"] --> c
  p2["SelectInputContext.Provider"] --> c
  c --> u0["BaseSelect"]
```

**Components built on SelectInput**

- [BaseSelect](rc-component-select-baseselect.md)

## Similarity

```mermaid
quadrantChart
    title SelectInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectInput: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseSelect: [0.48, 0.32]
    Cascader: [0.48, 0.43]
    GenericTreeSelect: [0.48, 0.40]
    TypedSelect: [0.48, 0.38]
    PaginationPage: [0.44, 0.40]
    PanelPicker: [0.43, 0.37]
    ColorPickerPanel: [0.43, 0.41]
    ComboboxChipRemove: [0.43, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseSelect](rc-component-select-baseselect.md) | @rc-component/select | React | 63.6 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) | @rc-component/cascader | React | 70.3 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [GenericTreeSelect](../react-component-tree-select/rc-component-tree-select-generictreeselect.md) | @rc-component/tree-select | React | 68.5 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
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
