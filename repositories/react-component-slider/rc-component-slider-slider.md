---
component: react-component/slider#es/Slider.js:Slider
name: Slider
repository: react-component/slider
origin: installed
owner: null
ownerSource: null
version: 1.2.2
score: 57.75
dimensions:
  accessibility: 0.5
  api-design: 0.5714
  code-quality: 0.7278
  composition: 0.375
  dependencies: 1
  documentation: 0.5
  i18n: 0
  performance: 0.6667
  resilience: 0.7549
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-inputs
  - input-documentation
  - keyboard-operability
  - required-input-defaults
  - simple-functions
  - ssr-compatibility
  - test-existence
  - translatable-text
  - tree-shakability
  - typed-inputs
similar:
  - react-component/color-picker#es/ColorPicker.js:ColorPicker
  - ant-design/ant-design#components/radio/group.tsx:Group
  - mui/base-ui#slider/root/SliderRoot.mjs:SliderRoot
  - react-component/rate#es/Rate.js:Rate
  - react-component/cascader#es/Cascader.js:Cascader
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 6bfb959c2f38
---

# Slider

[← all components](../../README.md) · 57.8 · react · react-component/slider

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Slider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Slider"]{0.500, 1.000, 0.571, 0.500, 0.000, 0.667, 0.728, 1.000, 0.000, 0.755, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 · 1 could not be checked | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 5 of 6 | 73% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 75% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 44 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, style, classNames, styles, id, disabled, keyboard, autoFocus, onFocus, onBlur, min, max, step, value, defaultValue, range, count, onChange, onBeforeChange, onAfterChange, onChangeComplete, allowCross, pushable, reverse, vertical, included, startPoint, trackStyle, handleStyle, railStyle, dotStyle, activeDotStyle, marks, dots, handleRender, activeHandleRender, track, tabIndex, ariaLabelForHandle, ariaLabelledByForHandle, ariaDescribedByForHandle, ariaRequired, ariaValueTextFormatterForHandle. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 72 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, className, style, classNames, styles, id, disabled, keyboard, autoFocus, onFocus, onBlur, min, max, step, value, defaultValue, range, count, onChange, onBeforeChange, onAfterChange, onChangeComplete, allowCross, pushable, reverse, vertical, included, startPoint, trackStyle, handleStyle, railStyle, dotStyle, activeDotStyle, marks, dots, handleRender, activeHandleRender, track, tabIndex, ariaLabelForHandle, ariaLabelledByForHandle, ariaDescribedByForHandle, ariaRequired, ariaValueTextFormatterForHandle. |
| Missing required inputs | Resilience & Error Handling | 26% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'className', 'style', 'id', 'autoFocus', 'onFocus', 'onBlur', 'value', 'defaultValue', 'range', 'onChange', 'startPoint', 'trackStyle', 'handleStyle', 'railStyle', 'dotStyle', 'activeDotStyle', 'dots', 'handleRender', 'activeHandleRender', 'track', 'ariaLabelForHandle', 'ariaLabelledByForHandle', 'ariaDescribedByForHandle', 'ariaRequired', 'ariaValueTextFormatterForHandle', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 3 deep: 1 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SliderContext.Provider
└─ div                  text from computed
   ├─ div
   ├─ Tracks            when track is not false
   ├─ Steps
   ├─ Handles           onFocus onBlur
   └─ Marks
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Marks** — Interactive, with no accessible name.
- (!) **Marks** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Handles](rc-component-slider-handles.md) | `./Handles` | 63.3 |
| Marks | `./Marks` | _not audited_ |
| SliderContext.Provider | `./context` | _not audited_ |
| Steps | `./Steps` | _not audited_ |
| Tracks | `./Tracks` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Slider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Slider: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorPicker · rc-component/color-picker: [0.82, 0.79]
    Group: [0.69, 0.89]
    SliderRoot: [0.41, 0.76]
    Rate: [0.26, 0.90]
    Cascader: [0.23, 0.86]
    Input: [0.16, 0.59]
    AccordionRoot: [0.16, 0.88]
    ToggleGroup: [0.08, 0.69]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [ColorPicker · @rc-component/color-picker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.37 | 1 | [Group](../ant-design-ant-design/antd-components-radio-group-group.md) |
| 0.39 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.40 | 1 | [Rate](../react-component-rate/rc-component-rate-rate.md) |
| 0.40 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.40 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.40 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.41 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.42 | 1 | [ColorPicker · antd](../ant-design-ant-design/antd-colorpicker.md) |
| 0.42 | 1 | [TextArea](../react-component-input/rc-component-input-textarea.md) |
| 0.42 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.43 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.43 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.43 | 1 | [ComboboxProvider](../leboncoin-spark-web/spark-ui-components-comboboxprovider.md) |
| 0.43 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.43 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.43 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.43 | 1 | [RadioGroup](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.44 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.44 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.44 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.44 | 1 | [ResizableTextArea](../react-component-input/rc-component-input-resizabletextarea.md) |
| 0.44 | 1 | [Checkbox](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |
| 0.44 | 1 | [DropdownProvider](../leboncoin-spark-web/spark-ui-components-dropdownprovider.md) |
| 0.45 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.45 | 1 | [CheckboxRoot](../mui-base-ui/base-ui-react-checkboxroot.md) |
| 0.45 | 1 | [SelectProvider](../leboncoin-spark-web/spark-ui-components-selectprovider.md) |
| 0.45 | 1 | [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) |
| 0.45 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.45 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.45 | 1 | [OTPFieldRoot](../mui-base-ui/base-ui-react-otpfieldroot.md) |
| 0.46 | 1 | [NavigationMenuRoot](../mui-base-ui/base-ui-react-navigationmenuroot.md) |
| 0.46 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.46 | 1 | [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) |
| 0.46 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.46 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.46 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.46 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.46 | 1 | [NumberFieldRoot](../mui-base-ui/base-ui-react-numberfieldroot.md) |
| 0.47 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |

## Where these numbers came from

- Source: `es/Slider.js`
- Read on 2026-12-02
- Fingerprint `6bfb959c2f38`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
