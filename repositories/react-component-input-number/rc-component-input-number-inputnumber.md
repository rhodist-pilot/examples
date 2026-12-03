---
component: react-component/input-number#es/InputNumber.js:InputNumber
name: InputNumber
repository: react-component/input-number
origin: installed
owner: tsjxyz@gmail.com
ownerSource: manifest
version: 1.8.1
score: 68.88
dimensions:
  accessibility: 0.94
  api-design: 0.5714
  code-quality: 0.6967
  composition: 0.6
  dependencies: 1
  documentation: 0.5
  i18n: 0.75
  performance: 0.6667
  resilience: 0.8182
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
  - form-integration
  - input-documentation
  - required-input-defaults
  - semantic-elements
  - simple-functions
  - small-files
  - test-existence
  - tree-shakability
  - typed-inputs
similar:
  - react-component/notification#es/Notification.js:Notification
  - react-component/switch#es/index.js:Switch
  - ant-design/x#es/sender/SenderSwitch.js:SenderSwitch
  - ant-design/ant-design#components/radio/group.tsx:Group
  - react-component/mentions#es/Mentions.js:Mentions
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: b796b9033f4f
---

# InputNumber

[← all components](../../README.md) · 68.9 · react · react-component/input-number

**Author:** <tsjxyz@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title InputNumber
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["InputNumber"]{0.940, 1.000, 0.571, 0.500, 0.000, 0.667, 0.697, 1.000, 0.750, 0.818, 0.600, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 8 | 94% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 4 of 6 | 70%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 75% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 82% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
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
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 39 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: mode, prefixCls, className, style, classNames, styles, min, max, step, defaultValue, value, disabled, readOnly, upHandler, downHandler, keyboard, changeOnWheel, controls, prefix, suffix, allowClear, stringMode, parser, formatter, precision, decimalSeparator, onChange, onClear, onInput, onPressEnter, onStep, onMouseDown, onClick, onMouseUp, onMouseLeave, onMouseMove, onMouseEnter, onMouseOut, changeOnBlur. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 107 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: mode, prefixCls, className, style, classNames, styles, min, max, step, defaultValue, value, disabled, readOnly, upHandler, downHandler, keyboard, changeOnWheel, controls, prefix, suffix, allowClear, stringMode, parser, formatter, precision, decimalSeparator, onChange, onClear, onInput, onPressEnter, onStep, onMouseDown, onClick, onMouseUp, onMouseLeave, onMouseMove, onMouseEnter, onMouseOut, changeOnBlur. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Missing required inputs | Resilience & Error Handling | 45% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'className', 'style', 'min', 'max', 'disabled', 'upHandler', 'downHandler', 'keyboard', 'prefix', 'suffix', 'allowClear', 'precision', 'onClick', 'onMouseUp', 'onMouseLeave', 'onMouseMove', 'onMouseEnter', 'onMouseOut', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| File size | Code Quality | 68% | The component is small enough to read in one sitting. | The component is 492 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/InputNumber.js:1` | `no-func-assign` | error | '_extends' is a function. |
| `es/InputNumber.js:208` | `react/exhaustive-deps` | error | React Hook useMemo has unnecessary dependency: precision |
| `es/InputNumber.js:209` | `react/exhaustive-deps` | error | React Hook useMemo has unnecessary dependency: precision |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 2 deep: 2 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div       text from computed  ·  onFocus onBlur onKeyDown onKeyUp
├─ div    text from prop  ·  when isReactRenderable(…) is true
├─ input  role="spinbutton"  ·  aria-valuemin="(dynamic)"  ·  aria-valuemax="(dynamic)"  ·  aria-valuenow="(dynamic)"
├─ div    text from prop  ·  when clearConfig.disabled is false or hasSuffix is true
└─ div    text from prop  ·  when mode is 'input' and controls is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title InputNumber
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    InputNumber: [0.93, 0.50] radius: 8, color: #1a7f37
    Notification: [0.82, 0.55]
    Switch: [0.71, 0.65]
    SenderSwitch: [0.51, 0.23]
    Group: [0.46, 0.44]
    Mentions: [0.43, 0.23]
    ThoughtChain.Item: [0.42, 0.10]
    ColorPicker · rc-component/color-picker: [0.26, 0.36]
    TextArea: [0.08, 0.56]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.51 | 1 | [Notification](../react-component-notification/rc-component-notification-notification.md) |
| 0.52 | 1 | [Switch](../react-component-switch/rc-component-switch-switch.md) |
| 0.54 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.54 | 1 | [Group](../ant-design-ant-design/antd-components-radio-group-group.md) |
| 0.54 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.54 | 1 | [ThoughtChain.Item](../ant-design-x/ant-design-x-thoughtchain-item.md) |
| 0.55 | 1 | [ColorPicker · @rc-component/color-picker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.57 | 1 | [TextArea](../react-component-input/rc-component-input-textarea.md) |
| 0.58 | 1 | [NumberFieldRoot](../mui-base-ui/base-ui-react-numberfieldroot.md) |
| 0.58 | 1 | [CheckboxRoot](../mui-base-ui/base-ui-react-checkboxroot.md) |
| 0.58 | 1 | [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) |
| 0.58 | 1 | [Slider](../react-component-slider/rc-component-slider-slider.md) |
| 0.58 | 1 | [ResizableTextArea](../react-component-input/rc-component-input-resizabletextarea.md) |
| 0.58 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.59 | 1 | [ColorPicker · antd](../ant-design-ant-design/antd-colorpicker.md) |
| 0.59 | 1 | [Checkbox · @rc-component/checkbox](../react-component-checkbox/rc-component-checkbox-checkbox.md) |
| 0.59 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.59 | 2 | [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdicon-icon.md), [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdiconlight-icon.md) |
| 0.59 | 1 | [Checkbox · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |
| 0.59 | 1 | [OTPFieldRoot](../mui-base-ui/base-ui-react-otpfieldroot.md) |
| 0.59 | 1 | [IconButton](../leboncoin-spark-android/spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.60 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.60 | 1 | [NavigationRailItem](../leboncoin-spark-android/spark-navigationrailitem.md) |
| 0.60 | 1 | [ButtonToggle](../leboncoin-spark-android/spark-catalog-buttontoggle.md) |
| 0.60 | 1 | [Rate](../react-component-rate/rc-component-rate-rate.md) |
| 0.60 | 1 | [Star](../react-component-rate/rc-component-rate-star.md) |
| 0.60 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.60 | 1 | [ColorClear](../ant-design-ant-design/antd-colorclear.md) |
| 0.60 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.61 | 1 | [SparkChipSelectable](../leboncoin-spark-android/spark-sparkchipselectable.md) |
| 0.61 | 1 | [SparkChip](../leboncoin-spark-android/spark-sparkchip.md) |
| 0.61 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.61 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.61 | 1 | [SparkNavigationRailItem](../leboncoin-spark-android/spark-sparknavigationrailitem.md) |
| 0.61 | 1 | [ConfiguredRadioButton](../leboncoin-spark-android/spark-catalog-configuredradiobutton.md) |
| 0.61 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.61 | 1 | [Sources](../ant-design-x/ant-design-x-sources.md) |
| 0.61 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.61 | 1 | [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-icon-icon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/InputNumber.js`
- Read on 2026-12-02
- Fingerprint `b796b9033f4f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
