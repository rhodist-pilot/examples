---
component: react-component/tree-select#es/TreeSelect.js:GenericTreeSelect
name: GenericTreeSelect
repository: react-component/tree-select
origin: installed
owner: smith3816@gmail.com
ownerSource: manifest
version: 1.19.0
score: 61.98
dimensions:
  accessibility: null
  api-design: 0.5714
  code-quality: 0.7144
  composition: 1
  dependencies: 1
  documentation: 0.2143
  i18n: null
  performance: 0.5952
  resilience: 0.7597
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - input-documentation
  - required-input-defaults
  - simple-functions
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/cascader#es/Cascader.js:Cascader
  - react-component/select#es/Select.js:TypedSelect
  - mui/base-ui#slider/root/SliderRoot.mjs:SliderRoot
  - react-component/mentions#es/Mentions.js:Mentions
  - mui/base-ui#accordion/root/AccordionRoot.mjs:AccordionRoot
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 81bde488b400
---

# GenericTreeSelect

[← all components](../../README.md) · 62.0 · react · react-component/tree-select

**Author:** <smith3816@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title GenericTreeSelect
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["GenericTreeSelect"]{1.000, 0.571, 0.214, 0.000, 0.595, 0.714, 1.000, 0.760, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 71% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 76% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 48 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, prefixCls, value, defaultValue, onChange, onSelect, onDeselect, showSearch, searchValue, inputValue, onSearch, autoClearSearchValue, filterTreeNode, treeNodeFilterProp, showCheckedStrategy, treeNodeLabelProp, multiple, treeCheckable, treeCheckStrictly, labelInValue, maxCount, fieldNames, treeDataSimpleMode, treeData, children, loadData, treeLoadedKeys, onTreeLoad, treeDefaultExpandAll, treeExpandedKeys, treeDefaultExpandedKeys, onTreeExpand, treeExpandAction, virtual, listHeight, listItemHeight, listItemScrollOffset, onPopupVisibleChange, popupMatchSelectWidth, treeLine, treeIcon, showTreeIcon, switcherIcon, treeMotion, treeTitleRender, onPopupScroll, classNames, styles. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 62 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: id, prefixCls, value, defaultValue, onChange, onSelect, onDeselect, showSearch, searchValue, inputValue, onSearch, autoClearSearchValue, filterTreeNode, treeNodeFilterProp, showCheckedStrategy, treeNodeLabelProp, multiple, treeCheckable, treeCheckStrictly, labelInValue, maxCount, fieldNames, treeDataSimpleMode, treeData, children, loadData, treeLoadedKeys, onTreeLoad, treeDefaultExpandAll, treeExpandedKeys, treeDefaultExpandedKeys, onTreeExpand, treeExpandAction, virtual, listHeight, listItemHeight, listItemScrollOffset, onPopupVisibleChange, popupMatchSelectWidth, treeLine, treeIcon, showTreeIcon, switcherIcon, treeMotion, treeTitleRender, onPopupScroll, classNames, styles. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Missing required inputs | Resilience & Error Handling | 28% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'id', 'value', 'defaultValue', 'showSearch', 'searchValue', 'inputValue', 'filterTreeNode', 'treeNodeFilterProp', 'multiple', 'maxCount', 'fieldNames', 'treeDataSimpleMode', 'treeData', 'children', 'loadData', 'treeLoadedKeys', 'onTreeLoad', 'treeDefaultExpandAll', 'treeExpandedKeys', 'treeDefaultExpandedKeys', 'onTreeExpand', 'treeExpandAction', 'virtual', 'treeLine', 'treeIcon', 'showTreeIcon', 'switcherIcon', 'treeMotion', 'onPopupScroll', 'classNames', 'styles', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 18% | The component delivers 441.3 KB of code from outside its repository, most of it from @rc-component/select, @rc-component/tree, @rc-component/trigger. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/TreeSelect.js:1` | `no-func-assign` | error | '_extends' is a function. |
| `es/TreeSelect.js:217` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'treeTitleRender' |
| `es/TreeSelect.js:417` | `react/exhaustive-deps` | error | React Hook useCallback has unnecessary dependency: maxCount |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
TreeSelectContext.Provider
└─ LegacyContext.Provider
   └─ BaseSelect
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [BaseSelect](../react-component-select/rc-component-select-baseselect.md) | `@rc-component/select` | 58.6 |
| LegacyContext.Provider | `./LegacyContext` | _not audited_ |
| TreeSelectContext.Provider | `./TreeSelectContext` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title GenericTreeSelect
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    GenericTreeSelect: [0.93, 0.50] radius: 8, color: #1a7f37
    Cascader: [0.82, 0.68]
    TypedSelect: [0.80, 0.40]
    SliderRoot: [0.18, 0.58]
    Mentions: [0.17, 0.44]
    AccordionRoot: [0.15, 0.70]
    ToggleGroup: [0.11, 0.51]
    ColorPicker · antd: [0.08, 0.90]
    Dropdown: [0.08, 0.77]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.29 | 1 | [TypedSelect](../react-component-select/rc-component-select-typedselect.md) |
| 0.41 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.41 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.42 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.43 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.43 | 1 | [ColorPicker · antd](../ant-design-ant-design/antd-colorpicker.md) |
| 0.43 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.43 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.44 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.44 | 1 | [RadioGroup · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-radiogroup.md) |
| 0.44 | 1 | [RadioGroup · @base-ui/react](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.44 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.44 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.44 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.44 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.45 | 1 | [ColorPicker · @rc-component/color-picker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.45 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.45 | 1 | [Listbox](../tailwindlabs-headlessui/headlessui-react-listbox.md) |
| 0.45 | 1 | [ComboboxProvider](../leboncoin-spark-web/spark-ui-components-comboboxprovider.md) |
| 0.46 | 1 | [Attachments](../ant-design-x/ant-design-x-attachments.md) |
| 0.46 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.46 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.46 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.46 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.46 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.46 | 1 | [SelectProvider](../leboncoin-spark-web/spark-ui-components-selectprovider.md) |
| 0.46 | 1 | [DropdownProvider](../leboncoin-spark-web/spark-ui-components-dropdownprovider.md) |
| 0.46 | 1 | [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) |
| 0.47 | 1 | [Actions](../ant-design-x/ant-design-x-actions.md) |
| 0.47 | 1 | [Combobox](../tailwindlabs-headlessui/headlessui-react-combobox.md) |
| 0.47 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.47 | 1 | [ResizableTextArea](../react-component-input/rc-component-input-resizabletextarea.md) |
| 0.47 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.48 | 1 | [Switch](../tailwindlabs-headlessui/headlessui-react-switch.md) |
| 0.48 | 1 | [Checkbox](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |
| 0.48 | 1 | [BaseInput](../react-component-input/rc-component-input-baseinput.md) |
| 0.48 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.48 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/TreeSelect.js`
- Read on 2026-12-02
- Fingerprint `81bde488b400`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
