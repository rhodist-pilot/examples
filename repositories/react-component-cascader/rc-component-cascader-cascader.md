---
component: react-component/cascader#es/Cascader.js:Cascader
name: Cascader
repository: react-component/cascader
origin: installed
owner: afc163@gmail.com
ownerSource: manifest
version: 1.26.0
score: 66.45
dimensions:
  accessibility: null
  api-design: 0.5714
  code-quality: 0.8875
  composition: 1
  dependencies: 1
  documentation: 0.4375
  i18n: null
  performance: 0.5952
  resilience: 0.7333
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
  - react-component/tree-select#es/TreeSelect.js:GenericTreeSelect
  - react-component/select#es/Select.js:TypedSelect
  - mui/base-ui#accordion/root/AccordionRoot.mjs:AccordionRoot
  - react-component/mentions#es/Mentions.js:Mentions
  - mui/base-ui#slider/root/SliderRoot.mjs:SliderRoot
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 0c37fa6f5aad
---

# Cascader

[← all components](../../README.md) · 66.5 · react · react-component/cascader

**Author:** <afc163@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Cascader
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Cascader"]{1.000, 0.571, 0.438, 0.000, 0.595, 0.887, 1.000, 0.733, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Documentation | 0.10 | 70% | 3 of 7 | 44%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 89% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 73% |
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
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 29 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, prefixCls, fieldNames, defaultValue, value, changeOnSelect, onChange, displayRender, checkable, checkStrictly, showSearch, expandTrigger, options, popupPrefixCls, loadData, open, popupClassName, popupMenuColumnStyle, popupStyle, classNames, styles, placement, onPopupVisibleChange, expandIcon, loadingIcon, children, popupMatchSelectWidth, showCheckedStrategy, optionRender. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: id, prefixCls, fieldNames, defaultValue, value, changeOnSelect, onChange, displayRender, checkable, checkStrictly, showSearch, expandTrigger, options, popupPrefixCls, loadData, open, popupClassName, popupMenuColumnStyle, popupStyle, classNames, styles, placement, onPopupVisibleChange, expandIcon, loadingIcon, children, popupMatchSelectWidth, showCheckedStrategy, optionRender. |
| Missing required inputs | Resilience & Error Handling | 20% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'id', 'fieldNames', 'defaultValue', 'value', 'displayRender', 'checkable', 'showSearch', 'expandTrigger', 'options', 'loadData', 'open', 'popupClassName', 'popupMenuColumnStyle', 'popupStyle', 'classNames', 'styles', 'placement', 'loadingIcon', 'children', 'optionRender', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Complexity | Code Quality | 55% | No function in the component is too complex to follow. | The most complex function scores 19 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 18% | The component delivers 440.8 KB of code from outside its repository, most of it from @rc-component/select, @rc-component/tree, @rc-component/trigger. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/Cascader.js:1` | `no-func-assign` | error | '_extends' is a function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
CascaderContext.Provider
└─ BaseSelect
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [BaseSelect](../react-component-select/rc-component-select-baseselect.md) | `@rc-component/select` | 58.6 |
| CascaderContext.Provider | `./context` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Cascader
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Cascader: [0.93, 0.50] radius: 8, color: #1a7f37
    GenericTreeSelect: [0.82, 0.24]
    TypedSelect: [0.69, 0.10]
    AccordionRoot: [0.57, 0.52]
    Mentions: [0.50, 0.16]
    SliderRoot: [0.41, 0.36]
    ToggleGroup: [0.29, 0.26]
    Dropdown: [0.11, 0.63]
    CheckboxGroup: [0.08, 0.54]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [GenericTreeSelect](../react-component-tree-select/rc-component-tree-select-generictreeselect.md) |
| 0.29 | 1 | [TypedSelect](../react-component-select/rc-component-select-typedselect.md) |
| 0.30 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.30 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.30 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.31 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.31 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.31 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.32 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.32 | 1 | [RadioGroup · @base-ui/react](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.33 | 1 | [ColorPicker · antd](../ant-design-ant-design/antd-colorpicker.md) |
| 0.33 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.33 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.33 | 1 | [RadioGroup · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-radiogroup.md) |
| 0.34 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.34 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.34 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.34 | 1 | [ColorPicker · @rc-component/color-picker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.34 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.34 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.35 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.35 | 1 | [Attachments](../ant-design-x/ant-design-x-attachments.md) |
| 0.35 | 1 | [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) |
| 0.35 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.35 | 1 | [Listbox](../tailwindlabs-headlessui/headlessui-react-listbox.md) |
| 0.36 | 1 | [SelectProvider](../leboncoin-spark-web/spark-ui-components-selectprovider.md) |
| 0.36 | 1 | [ComboboxProvider](../leboncoin-spark-web/spark-ui-components-comboboxprovider.md) |
| 0.36 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.36 | 1 | [Actions](../ant-design-x/ant-design-x-actions.md) |
| 0.36 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.37 | 1 | [DropdownProvider](../leboncoin-spark-web/spark-ui-components-dropdownprovider.md) |
| 0.37 | 1 | [BaseInput](../react-component-input/rc-component-input-baseinput.md) |
| 0.37 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.37 | 1 | [Switch](../tailwindlabs-headlessui/headlessui-react-switch.md) |
| 0.37 | 2 | [Document · next](../vercel-next-js/next-document.md), [Document · next](../vercel-next-js/next-document.md) |
| 0.37 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.37 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.37 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/Cascader.js`
- Read on 2026-12-02
- Fingerprint `0c37fa6f5aad`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
