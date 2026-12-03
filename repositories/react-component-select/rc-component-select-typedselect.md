---
component: react-component/select#es/Select.js:TypedSelect
name: TypedSelect
repository: react-component/select
origin: installed
owner: null
ownerSource: null
version: 1.12.1
score: 59.51
dimensions:
  accessibility: null
  api-design: 0.5714
  code-quality: 0.7178
  composition: 1
  dependencies: 1
  documentation: 0.2143
  i18n: null
  performance: 0.5238
  resilience: 0.44
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - few-inputs
  - input-documentation
  - loading-state-handling
  - required-input-defaults
  - simple-functions
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/tree-select#es/TreeSelect.js:GenericTreeSelect
  - react-component/cascader#es/Cascader.js:Cascader
  - react-component/mentions#es/Mentions.js:Mentions
  - mui/base-ui#slider/root/SliderRoot.mjs:SliderRoot
  - ant-design/x#es/attachments/index.js:Attachments
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 370e826d3219
---

# TypedSelect

[← all components](../../README.md) · 59.5 · react · react-component/select

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TypedSelect
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TypedSelect"]{1.000, 0.571, 0.214, 0.000, 0.524, 0.718, 1.000, 0.440, 1.000, 1.000}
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
| Performance | 0.05 | 60% | 1 of 2 | 52%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 72% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 44%, below threshold |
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
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 34 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, mode, prefixCls, backfill, fieldNames, showSearch, searchValue, onSearch, autoClearSearchValue, filterOption, optionFilterProp, filterSort, onSelect, onDeselect, onActive, popupMatchSelectWidth, optionLabelProp, options, optionRender, children, defaultActiveFirstOption, menuItemSelectedIcon, virtual, direction, listHeight, listItemHeight, labelRender, value, defaultValue, labelInValue, onChange, maxCount, classNames, styles. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 78 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: id, mode, prefixCls, backfill, fieldNames, showSearch, searchValue, onSearch, autoClearSearchValue, filterOption, optionFilterProp, filterSort, onSelect, onDeselect, onActive, popupMatchSelectWidth, optionLabelProp, options, optionRender, children, defaultActiveFirstOption, menuItemSelectedIcon, virtual, direction, listHeight, listItemHeight, labelRender, value, defaultValue, labelInValue, onChange, maxCount, classNames, styles. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Missing required inputs | Resilience & Error Handling | 20% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'id', 'mode', 'backfill', 'fieldNames', 'showSearch', 'searchValue', 'autoClearSearchValue', 'filterOption', 'onSelect', 'onDeselect', 'options', 'optionRender', 'children', 'defaultActiveFirstOption', 'menuItemSelectedIcon', 'virtual', 'direction', 'labelRender', 'value', 'defaultValue', 'onChange', 'maxCount', 'classNames', 'styles', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 7% | Raw bundle is 88152 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Dependency weight | Performance | 29% | The component delivers 240.6 KB of code from outside its repository, most of it from @rc-component/trigger, @rc-component/virtual-list, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Lint violations | Code Quality | 40% | Fix the 4 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

4 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/Select.js:1` | `no-func-assign` | error | '_extends' is a function. |
| `es/Select.js:224` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'setSearchValue', and 'mode' |
| `es/Select.js:301` | `react/exhaustive-deps` | error | React Hook useMemo has a missing dependency: 'sorter' |
| `es/Select.js:302` | `react/exhaustive-deps` | error | React Hook useMemo has unnecessary dependency: mergedSearchValue |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SelectContext.Provider
└─ BaseSelect
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [BaseSelect](rc-component-select-baseselect.md) | `./BaseSelect` | 58.6 |
| SelectContext.Provider | `./SelectContext` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title TypedSelect
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TypedSelect: [0.93, 0.50] radius: 8, color: #1a7f37
    GenericTreeSelect: [0.82, 0.61]
    Cascader: [0.81, 0.80]
    Mentions: [0.22, 0.55]
    SliderRoot: [0.18, 0.70]
    Attachments: [0.17, 0.64]
    AccordionRoot: [0.16, 0.82]
    ToggleGroup: [0.11, 0.62]
    Dropdown: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [GenericTreeSelect](../react-component-tree-select/rc-component-tree-select-generictreeselect.md) |
| 0.29 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.38 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.39 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.39 | 1 | [Attachments](../ant-design-x/ant-design-x-attachments.md) |
| 0.39 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.40 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.41 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.41 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.41 | 1 | [ColorPicker · antd](../ant-design-ant-design/antd-colorpicker.md) |
| 0.41 | 1 | [RadioGroup · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-radiogroup.md) |
| 0.41 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.41 | 1 | [Input](rc-component-select-input.md) |
| 0.41 | 1 | [RadioGroup · @base-ui/react](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.42 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.42 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.42 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.42 | 1 | [ColorPicker · @rc-component/color-picker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.42 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.43 | 1 | [Listbox](../tailwindlabs-headlessui/headlessui-react-listbox.md) |
| 0.43 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.43 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.43 | 1 | [Actions](../ant-design-x/ant-design-x-actions.md) |
| 0.43 | 1 | [ComboboxProvider](../leboncoin-spark-web/spark-ui-components-comboboxprovider.md) |
| 0.44 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.44 | 1 | [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) |
| 0.44 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.44 | 1 | [SelectProvider](../leboncoin-spark-web/spark-ui-components-selectprovider.md) |
| 0.44 | 1 | [Switch](../tailwindlabs-headlessui/headlessui-react-switch.md) |
| 0.44 | 1 | [Combobox](../tailwindlabs-headlessui/headlessui-react-combobox.md) |
| 0.44 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.44 | 1 | [DropdownProvider](../leboncoin-spark-web/spark-ui-components-dropdownprovider.md) |
| 0.44 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.45 | 1 | [ResizableTextArea](../react-component-input/rc-component-input-resizabletextarea.md) |
| 0.45 | 1 | [BaseInput](../react-component-input/rc-component-input-baseinput.md) |
| 0.45 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.45 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.46 | 1 | [Checkbox](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |
| 0.46 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/Select.js`
- Read on 2026-12-02
- Fingerprint `370e826d3219`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
