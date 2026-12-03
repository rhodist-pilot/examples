---
component: react-component/input#es/ResizableTextArea.js:ResizableTextArea
name: ResizableTextArea
repository: react-component/input
origin: installed
owner: null
ownerSource: null
version: 1.4.2
score: 67.36
dimensions:
  accessibility: 1
  api-design: 0.6667
  code-quality: 0.9375
  composition: 0.6
  dependencies: 1
  documentation: 0.2143
  i18n: null
  performance: 0.6667
  resilience: 0.4
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - form-integration
  - input-documentation
  - required-input-defaults
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/mentions#es/Mentions.js:Mentions
  - mui/base-ui#switch/root/SwitchRoot.mjs:SwitchRoot
  - react-component/checkbox#es/index.js:Checkbox
  - mui/base-ui#checkbox/root/CheckboxRoot.mjs:CheckboxRoot
  - react-component/select#es/SelectInput/Input.js:Input
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 8c282dd47a06
---

# ResizableTextArea

[← all components](../../README.md) · 67.4 · react · react-component/input

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ResizableTextArea
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ResizableTextArea"]{1.000, 1.000, 0.667, 0.214, 0.000, 0.667, 0.938, 1.000, 0.400, 0.600, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 6 of 6 | 94% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 40%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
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
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, defaultValue, value, autoSize, onResize, className, style, disabled, onChange, onInternalAutoSize. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, defaultValue, value, autoSize, onResize, className, style, disabled, onChange, onInternalAutoSize. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Missing required inputs | Resilience & Error Handling | 40% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'defaultValue', 'value', 'className', 'style', 'disabled', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/ResizableTextArea.js:1` | `no-func-assign` | error | '_extends' is a function. |
| `es/ResizableTextArea.js:62` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has a missing dependency: 'startResize' |
| `es/ResizableTextArea.js:69` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has missing dependencies: 'maxRows', and 'minRows' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ResizeObserver
└─ textarea
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ResizeObserver | `@rc-component/resize-observer` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [TextArea](rc-component-input-textarea.md) | 70.8 |

## How it compares

```mermaid
quadrantChart
    title ResizableTextArea
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ResizableTextArea: [0.93, 0.50] radius: 8, color: #1a7f37
    Mentions: [0.82, 0.14]
    SwitchRoot: [0.38, 0.54]
    Checkbox · rc-component/checkbox: [0.37, 0.72]
    CheckboxRoot: [0.23, 0.47]
    Input: [0.13, 0.10]
    CheckboxGroup: [0.12, 0.48]
    MenuRadioGroupPlain: [0.12, 0.48]
    AccordionRoot: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.32 | 1 | [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) |
| 0.32 | 1 | [Checkbox · @rc-component/checkbox](../react-component-checkbox/rc-component-checkbox-checkbox.md) |
| 0.34 | 1 | [CheckboxRoot](../mui-base-ui/base-ui-react-checkboxroot.md) |
| 0.35 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.35 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.35 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.36 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.36 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.36 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.36 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.36 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.37 | 1 | [OTPFieldRoot](../mui-base-ui/base-ui-react-otpfieldroot.md) |
| 0.37 | 1 | [RadioGroup](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.38 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.38 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.38 | 1 | [ColorPicker · @rc-component/color-picker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.38 | 1 | [TextArea](rc-component-input-textarea.md) |
| 0.39 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.39 | 1 | [RadioRoot](../mui-base-ui/base-ui-react-radioroot.md) |
| 0.39 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.40 | 1 | [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) |
| 0.40 | 1 | [ColorPicker · antd](../ant-design-ant-design/antd-colorpicker.md) |
| 0.41 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.41 | 1 | [NumberFieldRoot](../mui-base-ui/base-ui-react-numberfieldroot.md) |
| 0.41 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.41 | 1 | [MenuCheckboxItem](../mui-base-ui/base-ui-react-menucheckboxitem.md) |
| 0.41 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.42 | 1 | [MenuPopupPlain](../mui-base-ui/base-ui-react-menupopupplain.md) |
| 0.42 | 2 | [ColorAlphaInput](../ant-design-ant-design/antd-coloralphainput.md), [ColorHexInput](../ant-design-ant-design/antd-colorhexinput.md) |
| 0.42 | 1 | [NavigationMenuRoot](../mui-base-ui/base-ui-react-navigationmenuroot.md) |
| 0.42 | 1 | [Checkbox · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |
| 0.42 | 1 | [PopoverPopup](../mui-base-ui/base-ui-react-popoverpopup.md) |
| 0.42 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.42 | 2 | [DialogPopup](../mui-base-ui/base-ui-react-dialogpopup.md), [DrawerPopup](../mui-base-ui/base-ui-react-drawerpopup.md) |
| 0.42 | 1 | [SelectItem](../mui-base-ui/base-ui-react-selectitem.md) |
| 0.42 | 1 | [InputField](../leboncoin-spark-web/spark-inputfield.md) |
| 0.42 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/ResizableTextArea.js`
- Read on 2026-12-02
- Fingerprint `8c282dd47a06`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
