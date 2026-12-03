---
component: ant-design/x#es/sender/Sender.js:Sender
name: Sender
repository: ant-design/x
origin: installed
owner: null
ownerSource: null
version: 2.10.0
score: 59.3
dimensions:
  accessibility: 0.5
  api-design: 0.5714
  code-quality: 0.6667
  composition: 0.75
  dependencies: 1
  documentation: 0.3125
  i18n: 0.6667
  performance: 0.5
  resilience: 0.7857
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - keyboard-operability
  - required-input-defaults
  - simple-functions
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - ant-design/x#es/sender/SenderSwitch.js:SenderSwitch
  - react-component/color-picker#es/ColorPicker.js:ColorPicker
  - react-component/slider#es/Slider.js:Slider
  - ant-design/ant-design#components/radio/group.tsx:Group
  - react-component/cascader#es/Cascader.js:Cascader
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 62487a433b71
---

# Sender

[← all components](../../README.md) · 59.3 · react · ant-design/x

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Sender
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Sender"]{0.500, 1.000, 0.571, 0.313, 0.000, 0.500, 0.667, 1.000, 0.667, 0.786, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Documentation | 0.10 | 70% | 2 of 7 | 31%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 67%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 79% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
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
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 31 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 13 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, styles, classNames, className, rootClassName, style, defaultValue, value, slotConfig, readOnly, submitType, onSubmit, loading, components, onCancel, onChange, suffix, onKeyUp, onKeyDown, disabled, allowSpeech, prefix, footer, header, onPaste, onPasteFile, autoSize, placeholder, onFocus, onBlur, skill. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 30 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, styles, classNames, className, rootClassName, style, defaultValue, value, slotConfig, readOnly, submitType, onSubmit, loading, components, onCancel, onChange, suffix, onKeyUp, onKeyDown, disabled, allowSpeech, prefix, footer, header, onPaste, onPasteFile, autoSize, placeholder, onFocus, onBlur, skill. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Missing required inputs | Resilience & Error Handling | 36% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'className', 'rootClassName', 'style', 'value', 'readOnly', 'onSubmit', 'components', 'onCancel', 'onKeyUp', 'onKeyDown', 'disabled', 'allowSpeech', 'onPaste', 'onPasteFile', 'placeholder', 'onFocus', 'onBlur', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 104320 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Dependency weight | Performance | 30% | The component delivers 235.3 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @rc-component/motion. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/sender/Sender.js:219` | `react/exhaustive-deps` | error | React hook useMemo depends on `triggerSend`, which changes every render |
| `es/sender/Sender.js:219` | `react/exhaustive-deps` | error | React hook useMemo depends on `triggerValueChange`, which changes every render |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

10 elements, nested 5 deep: 1 interactive, 6 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ SenderContext.Provider
   └─ ActionButtonContext.Provider   text from computed
      ├─ SendHeaderContext.Provider  text from prop  ·  when headerNode is true
      ├─ div                         text from computed
      │  ├─ div                      text from prop  ·  when prefixNode is true
      │  ├─ SlotTextArea             when isSlotMode is true
      │  ├─ TextArea                 when isSlotMode is false
      │  └─ div                      text from prop  ·  when suffixNode is true
      └─ div                         text from prop  ·  when footerNode is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **TextArea** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ActionButtonContext.Provider | `./components/ActionButton` | _not audited_ |
| SenderContext.Provider | `./context` | _not audited_ |
| SendHeaderContext.Provider | `./SenderHeader` | _not audited_ |
| [SlotTextArea](ant-design-x-slottextarea.md) | `./components/SlotTextArea` | 63.3 |
| [TextArea](ant-design-x-textarea.md) | `./components/TextArea` | 69.1 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Sender
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Sender: [0.93, 0.50] radius: 8, color: #1a7f37
    SenderSwitch: [0.82, 0.53]
    ColorPicker: [0.35, 0.62]
    Slider: [0.34, 0.47]
    Group: [0.28, 0.67]
    Cascader: [0.24, 0.66]
    Input · rc-component/select: [0.11, 0.51]
    Switch: [0.09, 0.90]
    QRCode: [0.08, 0.75]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.47 | 1 | [SenderSwitch](ant-design-x-senderswitch.md) |
| 0.50 | 1 | [ColorPicker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.50 | 1 | [Slider](../react-component-slider/rc-component-slider-slider.md) |
| 0.50 | 1 | [Group](../ant-design-ant-design/antd-components-radio-group-group.md) |
| 0.50 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.51 | 1 | [Input · @rc-component/select](../react-component-select/rc-component-select-input.md) |
| 0.51 | 1 | [Switch](../tailwindlabs-headlessui/headlessui-react-switch.md) |
| 0.51 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.52 | 1 | [Think](ant-design-x-think.md) |
| 0.52 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.52 | 1 | [RadioGroup · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-radiogroup.md) |
| 0.52 | 1 | [ThoughtChain.Item](ant-design-x-thoughtchain-item.md) |
| 0.52 | 1 | [ThoughtChain](ant-design-x-thoughtchain.md) |
| 0.53 | 1 | [Checkbox](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |
| 0.53 | 1 | [Listbox](../tailwindlabs-headlessui/headlessui-react-listbox.md) |
| 0.53 | 1 | [BaseSelect](../react-component-select/rc-component-select-baseselect.md) |
| 0.53 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.53 | 1 | [Rate](../react-component-rate/rc-component-rate-rate.md) |
| 0.53 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.53 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.53 | 1 | [Sources](ant-design-x-sources.md) |
| 0.54 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.54 | 1 | [Combobox](../tailwindlabs-headlessui/headlessui-react-combobox.md) |
| 0.54 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.54 | 1 | [Input · @rc-component/input](../react-component-input/rc-component-input-input.md) |
| 0.54 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.54 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.55 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.55 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.55 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.55 | 1 | [TextArea](../react-component-input/rc-component-input-textarea.md) |
| 0.55 | 1 | [TypedSelect](../react-component-select/rc-component-select-typedselect.md) |
| 0.56 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.56 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.56 | 1 | [List](../react-component-virtual-list/rc-component-virtual-list-list.md) |
| 0.56 | 1 | [RadioGroup · @base-ui/react](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.56 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.56 | 1 | [UploadList](../ant-design-ant-design/antd-uploadlist.md) |
| 0.56 | 1 | [ForwardBubbleList](ant-design-x-forwardbubblelist.md) |
| 0.56 | 1 | [ComboboxProvider](../leboncoin-spark-web/spark-ui-components-comboboxprovider.md) |

## Where these numbers came from

- Source: `es/sender/Sender.js`
- Read on 2026-12-02
- Fingerprint `62487a433b71`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
