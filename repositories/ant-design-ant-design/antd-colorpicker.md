---
component: ant-design/ant-design#components/color-picker/ColorPicker.tsx:ColorPicker
name: ColorPicker
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 72.45
dimensions:
  accessibility: null
  api-design: 0.4286
  code-quality: 0.8732
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.5
  resilience: 0.75
  security: 1
  testing: 0.9692
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - changelog
  - component-description
  - element-access
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - required-input-defaults
  - simple-functions
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - react-component/cascader#es/Cascader.js:Cascader
  - react-component/mentions#es/Mentions.js:Mentions
  - react-component/dropdown#es/Dropdown.js:Dropdown
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxContext.tsx:ComboboxProvider
  - mui/base-ui#collapsible/root/CollapsibleRoot.mjs:CollapsibleRoot
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: fff184722a03
---

# ColorPicker

[← all components](../../README.md) · 72.5 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ColorPicker
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ColorPicker"]{1.000, 0.429, 0.143, 0.969, 0.500, 0.873, 1.000, 0.000, 0.750, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 43%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 5 of 5 | 97% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 87% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 75% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 33 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: mode, value, defaultValue, format, defaultFormat, allowClear, presets, children, trigger, open, disabled, placement, arrow, panelRender, showText, style, className, size, rootClassName, prefixCls, styles, classNames, disabledAlpha, onFormatChange, onChange, onClear, onOpenChange, onChangeComplete, getPopupContainer, autoAdjustOverflow, destroyTooltipOnHide, destroyOnHidden, disabledFormat. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: mode, value, defaultValue, format, defaultFormat, allowClear, presets, children, trigger, open, disabled, placement, arrow, panelRender, showText, style, className, size, rootClassName, prefixCls, styles, classNames, disabledAlpha, onFormatChange, onChange, onClear, onOpenChange, onChangeComplete, getPopupContainer, autoAdjustOverflow, destroyTooltipOnHide, destroyOnHidden, disabledFormat. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 20% | No function in the component is too complex to follow. | The most complex function scores 26 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Missing required inputs | Resilience & Error Handling | 25% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'mode', 'value', 'defaultValue', 'format', 'defaultFormat', 'presets', 'open', 'arrow', 'panelRender', 'showText', 'style', 'className', 'size', 'rootClassName', 'prefixCls', 'styles', 'classNames', 'onClear', 'getPopupContainer', 'destroyTooltipOnHide', 'disabledFormat', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Popover          text from computed
└─ ColorTrigger  when children is false
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ColorTrigger](antd-colortrigger.md) | `./components/ColorTrigger` | 64.1 |
| [Popover](antd-popover.md) | `../popover` | 74.0 |

## How it compares

```mermaid
quadrantChart
    title ColorPicker
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ColorPicker · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    Cascader: [0.82, 0.30]
    Mentions: [0.65, 0.10]
    Dropdown: [0.45, 0.37]
    ComboboxProvider: [0.24, 0.51]
    CollapsibleRoot: [0.21, 0.30]
    SliderRoot: [0.18, 0.19]
    ColorPicker · rc-component/color-picker: [0.14, 0.23]
    AccordionRoot: [0.08, 0.28]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.34 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.35 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.36 | 1 | [ComboboxProvider](../leboncoin-spark-web/spark-ui-components-comboboxprovider.md) |
| 0.36 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.37 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.37 | 1 | [ColorPicker · @rc-component/color-picker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.37 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.37 | 1 | [DropdownProvider](../leboncoin-spark-web/spark-ui-components-dropdownprovider.md) |
| 0.38 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.39 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.39 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.39 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.39 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.40 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.40 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.40 | 1 | [ResizableTextArea](../react-component-input/rc-component-input-resizabletextarea.md) |
| 0.40 | 1 | [RadioGroup](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.40 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.40 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.41 | 1 | [BaseInput](../react-component-input/rc-component-input-baseinput.md) |
| 0.41 | 1 | [TypedSelect](../react-component-select/rc-component-select-typedselect.md) |
| 0.41 | 1 | [SelectProvider](../leboncoin-spark-web/spark-ui-components-selectprovider.md) |
| 0.41 | 1 | [Attachments](../ant-design-x/ant-design-x-attachments.md) |
| 0.41 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.42 | 1 | [Slider](../react-component-slider/rc-component-slider-slider.md) |
| 0.42 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.42 | 1 | [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) |
| 0.42 | 1 | [OTPFieldRoot](../mui-base-ui/base-ui-react-otpfieldroot.md) |
| 0.43 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.43 | 1 | [GenericTreeSelect](../react-component-tree-select/rc-component-tree-select-generictreeselect.md) |
| 0.43 | 2 | [Document · next](../vercel-next-js/next-document.md), [Document · next](../vercel-next-js/next-document.md) |
| 0.43 | 1 | [NumberFieldRoot](../mui-base-ui/base-ui-react-numberfieldroot.md) |
| 0.44 | 1 | [CheckboxRoot](../mui-base-ui/base-ui-react-checkboxroot.md) |
| 0.44 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.44 | 1 | [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) |
| 0.44 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.44 | 1 | [Checkbox](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/color-picker/ColorPicker.tsx`
- Read on 2026-12-02
- Fingerprint `fff184722a03`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
