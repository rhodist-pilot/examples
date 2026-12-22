---
name: TypedSelect
repository: react-component/select
source: es/Select.js
framework: React
written or installed: installed
owner: none
score: 67.13
findings:
  - component description
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - required input defaults
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TypedSelect

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TypedSelect
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["TypedSelect"]{1.0000, 0.7347, 0.0000, 0.5238, 0.7186, 1.0000, 0.1176, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: Option, OptGroup, id, mode, prefixCls, backfill, fieldNames, showSearch, searchValue, onSearch, autoClearSearchValue, filterOption, optionFilterProp, filterSort, onSelect, onDeselect, onActive, popupMatchSelectWidth, optionLabelProp, options, optionRender, children, defaultActiveFirstOption, menuItemSelectedIcon, virtual, direction, listHeight, listItemHeight, labelRender, value, defaultValue, labelInValue, onChange, maxCount, classNames, styles. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'Option', 'OptGroup', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 24 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 88152 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 241.5 KB of code from outside its repository, most of it from @rc-component/trigger, @rc-component/virtual-list, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 12876 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 78. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 413 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 4 errors. This does not affect the score. _Effort: medium._
  - `Select.js:1`: '\_extends' is a function.
  - `Select.js:224`: React Hook useEffect has missing dependencies: 'setSearchValue', and 'mode'
  - `Select.js:301`: React Hook useMemo has a missing dependency: 'sorter'
  - `Select.js:302`: React Hook useMemo has unnecessary dependency: mergedSearchValue
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 36 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BaseSelect"] --> c["TypedSelect"]
  p1["SelectContext.Provider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TypedSelect
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TypedSelect: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseSelect: [0.48, 0.44]
    Cascader: [0.48, 0.55]
    GenericTreeSelect: [0.48, 0.52]
    SelectInput: [0.48, 0.62]
    PaginationPage: [0.44, 0.51]
    PanelPicker: [0.43, 0.49]
    ColorPickerPanel: [0.43, 0.53]
    ComboboxChipRemove: [0.43, 0.84]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseSelect](rc-component-select-baseselect.md) | @rc-component/select | React | 63.6 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) | @rc-component/cascader | React | 70.3 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [GenericTreeSelect](../react-component-tree-select/rc-component-tree-select-generictreeselect.md) | @rc-component/tree-select | React | 68.5 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [SelectInput](rc-component-select-selectinput.md) | @rc-component/select | React | 74.3 | Both have a button that can respond to keys, take focus, carry a label and show content. | Not found in either: what it is for. |
| [PaginationPage](../rhodist-pilot-bits-ui/bits-ui-paginationpage.md) | bits-ui | Svelte | 68.0 | Both have a button that can respond to keys, carry a label, show content and be pressed. | Only this one has a button that can take focus. Not found in this one: what it is for. |
| [PanelPicker](../rhodist-pilot-ant-design/antd-panelpicker.md) | antd | React | 66.6 | Both have a button that can respond to keys, take focus, carry a label and be pressed. | Only PanelPicker has a button that can be disabled. Not found in either: what it is for. |
| [ColorPickerPanel](../rhodist-pilot-ant-design/antd-colorpickerpanel.md) | antd | React | 68.6 | Both have a button that can respond to keys, take focus, carry a label and be pressed. | Only ColorPickerPanel has a button that can be disabled. Not found in either: what it is for. |
| [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md) | @base-ui/react | React | 87.2 | Both have a button that can respond to keys, take focus, show content and be pressed. | Only this one can appear only sometimes, and has a button that can carry a label. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
