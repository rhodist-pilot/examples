---
component: react-component/rate#es/Rate.js:Rate
name: Rate
repository: react-component/rate
origin: installed
owner: null
ownerSource: null
version: 1.0.1
score: 65.79
dimensions:
  accessibility: null
  api-design: 0.5714
  code-quality: 0.6667
  composition: 0.75
  dependencies: 1
  documentation: 0.4375
  i18n: 1
  performance: 0.6667
  resilience: 0.8889
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-inputs
  - import-hygiene
  - input-documentation
  - simple-functions
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/select#es/SelectInput/Input.js:Input
  - ant-design/ant-design#components/radio/group.tsx:Group
  - react-component/slider#es/Slider.js:Slider
  - react-component/color-picker#es/ColorPicker.js:ColorPicker
  - mui/base-ui#slider/root/SliderRoot.mjs:SliderRoot
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: d065d0e66246
---

# Rate

[← all components](../../README.md) · 65.8 · react · react-component/rate

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Rate
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Rate"]{1.000, 0.571, 0.438, 0.000, 0.667, 0.667, 1.000, 1.000, 0.889, 0.750, 1.000}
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
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 4 of 6 | 67%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 2 | 89% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 20 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, defaultValue, value, count, allowHalf, allowClear, keyboard, character, characterRender, disabled, direction, tabIndex, autoFocus, onHoverChange, onChange, onFocus, onBlur, onKeyDown, onMouseLeave. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 37 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, className, defaultValue, value, count, allowHalf, allowClear, keyboard, character, characterRender, disabled, direction, tabIndex, autoFocus, onHoverChange, onChange, onFocus, onBlur, onKeyDown, onMouseLeave. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/Rate.js:1` | `no-func-assign` | error | '_extends' is a function. |
| `es/Rate.js:153` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'triggerFocus', 'autoFocus', and 'disabled' |
| `es/Rate.js:159` | `unicorn/no-new-array` | error | Do not use `new Array(singleArgument)`. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ul  text from prop  ·  onFocus onBlur onKeyDown
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Rate
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Rate: [0.93, 0.50] radius: 8, color: #1a7f37
    Input · rc-component/select: [0.82, 0.21]
    Group: [0.75, 0.57]
    Slider: [0.60, 0.10]
    ColorPicker · rc-component/color-picker: [0.34, 0.44]
    SliderRoot: [0.31, 0.41]
    Cascader: [0.16, 0.53]
    AccordionRoot: [0.14, 0.55]
    ToggleGroup: [0.08, 0.33]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.38 | 1 | [Input · @rc-component/select](../react-component-select/rc-component-select-input.md) |
| 0.39 | 1 | [Group](../ant-design-ant-design/antd-components-radio-group-group.md) |
| 0.40 | 1 | [Slider](../react-component-slider/rc-component-slider-slider.md) |
| 0.41 | 1 | [ColorPicker · @rc-component/color-picker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.42 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.43 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.43 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.43 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.43 | 1 | [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) |
| 0.43 | 1 | [SliderThumb](../mui-base-ui/base-ui-react-sliderthumb.md) |
| 0.44 | 1 | [TextArea](../react-component-input/rc-component-input-textarea.md) |
| 0.44 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.45 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.45 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.45 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.45 | 1 | [Checkbox](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |
| 0.45 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.45 | 1 | [RadioGroup · @base-ui/react](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.46 | 1 | [Input · @rc-component/input](../react-component-input/rc-component-input-input.md) |
| 0.46 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.46 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.47 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.47 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.47 | 1 | [NavigationMenuRoot](../mui-base-ui/base-ui-react-navigationmenuroot.md) |
| 0.47 | 1 | [ColorPicker · antd](../ant-design-ant-design/antd-colorpicker.md) |
| 0.48 | 1 | [ComboboxProvider](../leboncoin-spark-web/spark-ui-components-comboboxprovider.md) |
| 0.48 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.48 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.48 | 1 | [Switch](../react-component-switch/rc-component-switch-switch.md) |
| 0.48 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.48 | 1 | [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) |
| 0.48 | 1 | [ResizableTextArea](../react-component-input/rc-component-input-resizabletextarea.md) |
| 0.49 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.49 | 1 | [SelectProvider](../leboncoin-spark-web/spark-ui-components-selectprovider.md) |
| 0.49 | 1 | [BaseInput](../react-component-input/rc-component-input-baseinput.md) |
| 0.49 | 1 | [AvatarImage](../mui-base-ui/base-ui-react-avatarimage.md) |
| 0.49 | 1 | [Handle](../react-component-slider/rc-component-slider-handle.md) |
| 0.49 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.49 | 1 | [DropdownProvider](../leboncoin-spark-web/spark-ui-components-dropdownprovider.md) |
| 0.49 | 1 | [RadioGroup · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-radiogroup.md) |

## Where these numbers came from

- Source: `es/Rate.js`
- Read on 2026-12-02
- Fingerprint `d065d0e66246`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
