---
component: react-component/color-picker#es/ColorPicker.js:ColorPicker
name: ColorPicker
repository: react-component/color-picker
origin: installed
owner: null
ownerSource: null
version: 3.1.1
score: 64.63
dimensions:
  accessibility: null
  api-design: 0.7
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.375
  i18n: 0
  performance: 0.6667
  resilience: 0.8333
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - input-documentation
  - test-existence
  - translatable-text
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/checkbox/checkbox.tsx:Checkbox
  - mui/base-ui#field/control/FieldControl.mjs:FieldControl
  - react-component/listy#es/RawList/index.js:RawListWithRef
  - mui/base-ui#checkbox-group/CheckboxGroup.mjs:CheckboxGroup
  - mui/base-ui#accordion/root/AccordionRoot.mjs:AccordionRoot
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 1b8eb880517b
---

# ColorPicker

[← all components](../../README.md) · 64.6 · react · react-component/color-picker

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ColorPicker
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ColorPicker"]{1.000, 0.700, 0.375, 0.000, 0.667, 1.000, 1.000, 0.000, 0.833, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 70% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 2 of 2 | 83% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, defaultValue, prefixCls, onChange, onChangeComplete, className, style, panelRender, disabledAlpha, disabled, components. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: value, defaultValue, prefixCls, onChange, onChangeComplete, className, style, panelRender, disabledAlpha, disabled, components. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/ColorPicker.js:1` | `no-func-assign` | error | '_extends' is a function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div  text from computed
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ColorPicker
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ColorPicker · rc-component/color-picker: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox: [0.82, 0.90]
    FieldControl: [0.36, 0.56]
    RawListWithRef: [0.30, 0.39]
    CheckboxGroup: [0.23, 0.58]
    AccordionRoot: [0.22, 0.57]
    ToggleGroup: [0.21, 0.42]
    MenuRadioGroupPlain: [0.12, 0.58]
    Collapse: [0.08, 0.30]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [Checkbox](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |
| 0.31 | 1 | [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) |
| 0.31 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.31 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.31 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.31 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.32 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.32 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.32 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.32 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.32 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.33 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.33 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.33 | 1 | [Handle](../react-component-slider/rc-component-slider-handle.md) |
| 0.34 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.34 | 1 | [Switch](../tailwindlabs-headlessui/headlessui-react-switch.md) |
| 0.34 | 1 | [RawOptionList](../react-component-cascader/rc-component-cascader-rawoptionlist.md) |
| 0.34 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.34 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.34 | 1 | [RadioGroup](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.34 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.35 | 1 | [Content · @rc-component/notification](../react-component-notification/rc-component-notification-content.md) |
| 0.35 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.35 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.35 | 1 | [ScrollBar](../react-component-virtual-list/rc-component-virtual-list-scrollbar.md) |
| 0.35 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.36 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.36 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |
| 0.36 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.36 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.36 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.36 | 1 | [SelectProvider](../leboncoin-spark-web/spark-ui-components-selectprovider.md) |
| 0.36 | 1 | [Slider](../react-component-slider/rc-component-slider-slider.md) |
| 0.36 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.37 | 1 | [Group](../ant-design-ant-design/antd-components-radio-group-group.md) |
| 0.37 | 1 | [Mermaid](../ant-design-x/ant-design-x-mermaid.md) |
| 0.37 | 1 | [ColorPicker · antd](../ant-design-ant-design/antd-colorpicker.md) |
| 0.37 | 1 | [Content · @rc-component/dialog](../react-component-dialog/rc-component-dialog-content.md) |
| 0.37 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.37 | 1 | [DropdownProvider](../leboncoin-spark-web/spark-ui-components-dropdownprovider.md) |

## Where these numbers came from

- Source: `es/ColorPicker.js`
- Read on 2026-12-02
- Fingerprint `1b8eb880517b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
