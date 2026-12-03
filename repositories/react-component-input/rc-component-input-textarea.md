---
component: react-component/input#es/TextArea.js:TextArea
name: TextArea
repository: react-component/input
origin: installed
owner: null
ownerSource: null
version: 1.4.2
score: 70.76
dimensions:
  accessibility: 1
  api-design: 0.5714
  code-quality: 0.9125
  composition: 0.75
  dependencies: 1
  documentation: 0.375
  i18n: null
  performance: 0.6667
  resilience: 0.7917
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
  - input-documentation
  - required-input-defaults
  - simple-functions
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/input#es/Input.js:Input
  - react-component/mentions#es/Mentions.js:Mentions
  - react-component/input#es/ResizableTextArea.js:ResizableTextArea
  - react-component/select#es/SelectInput/Input.js:Input
  - react-component/slider#es/Slider.js:Slider
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 286f1c8999b5
---

# TextArea

[← all components](../../README.md) · 70.8 · react · react-component/input

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TextArea
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TextArea"]{1.000, 1.000, 0.571, 0.375, 0.000, 0.667, 0.912, 1.000, 0.792, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 5 of 6 | 91% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 79% |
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
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 25 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: defaultValue, value, onFocus, onBlur, onChange, allowClear, maxLength, onCompositionStart, onCompositionEnd, suffix, prefixCls, showCount, count, className, style, disabled, hidden, classNames, styles, onResize, onClear, onPressEnter, readOnly, autoSize, onKeyDown. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: defaultValue, value, onFocus, onBlur, onChange, allowClear, maxLength, onCompositionStart, onCompositionEnd, suffix, prefixCls, showCount, count, className, style, disabled, hidden, classNames, styles, onResize, onClear, onPressEnter, readOnly, autoSize, onKeyDown. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Missing required inputs | Resilience & Error Handling | 38% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'defaultValue', 'value', 'onChange', 'allowClear', 'maxLength', 'suffix', 'showCount', 'count', 'className', 'disabled', 'hidden', 'onClear', 'onPressEnter', 'readOnly', 'autoSize', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Complexity | Code Quality | 65% | No function in the component is too complex to follow. | The most complex function scores 17 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/TextArea.js:1` | `no-func-assign` | error | '_extends' is a function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
BaseInput
└─ ResizableTextArea  onKeyDown onFocus onBlur
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [BaseInput](rc-component-input-baseinput.md) | `./BaseInput` | 58.0 |
| [ResizableTextArea](rc-component-input-resizabletextarea.md) | `./ResizableTextArea` | 67.4 |

## How it compares

```mermaid
quadrantChart
    title TextArea
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TextArea: [0.93, 0.50] radius: 8, color: #1a7f37
    Input · rc-component/input: [0.82, 0.39]
    Mentions: [0.74, 0.19]
    ResizableTextArea: [0.59, 0.40]
    Input · rc-component/select: [0.46, 0.17]
    Slider: [0.32, 0.10]
    Rate: [0.20, 0.40]
    ColorPicker · antd: [0.14, 0.53]
    SwitchRoot: [0.08, 0.42]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [Input · @rc-component/input](rc-component-input-input.md) |
| 0.36 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.38 | 1 | [ResizableTextArea](rc-component-input-resizabletextarea.md) |
| 0.40 | 1 | [Input · @rc-component/select](../react-component-select/rc-component-select-input.md) |
| 0.42 | 1 | [Slider](../react-component-slider/rc-component-slider-slider.md) |
| 0.44 | 1 | [Rate](../react-component-rate/rc-component-rate-rate.md) |
| 0.44 | 1 | [ColorPicker · antd](../ant-design-ant-design/antd-colorpicker.md) |
| 0.45 | 1 | [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) |
| 0.45 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.46 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.46 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.46 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.46 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.46 | 1 | [CheckboxRoot](../mui-base-ui/base-ui-react-checkboxroot.md) |
| 0.46 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.46 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.47 | 1 | [Group](../ant-design-ant-design/antd-components-radio-group-group.md) |
| 0.47 | 1 | [RadioGroup](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.47 | 1 | [Switch](../react-component-switch/rc-component-switch-switch.md) |
| 0.47 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.47 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.47 | 1 | [Checkbox · @rc-component/checkbox](../react-component-checkbox/rc-component-checkbox-checkbox.md) |
| 0.48 | 1 | [ColorPicker · @rc-component/color-picker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.48 | 1 | [NumberFieldRoot](../mui-base-ui/base-ui-react-numberfieldroot.md) |
| 0.48 | 1 | [OTPFieldRoot](../mui-base-ui/base-ui-react-otpfieldroot.md) |
| 0.49 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.49 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.49 | 1 | [SliderThumb](../mui-base-ui/base-ui-react-sliderthumb.md) |
| 0.49 | 1 | [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) |
| 0.50 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.50 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.50 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.50 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.51 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.51 | 1 | [BaseSelect](../react-component-select/rc-component-select-baseselect.md) |
| 0.51 | 1 | [BaseInput](rc-component-input-baseinput.md) |
| 0.51 | 1 | [Checkbox · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |
| 0.51 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.51 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.51 | 1 | [NavigationMenuRoot](../mui-base-ui/base-ui-react-navigationmenuroot.md) |

## Where these numbers came from

- Source: `es/TextArea.js`
- Read on 2026-12-02
- Fingerprint `286f1c8999b5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
