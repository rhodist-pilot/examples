---
component: react-component/mentions#es/Mentions.js:Mentions
name: Mentions
repository: react-component/mentions
origin: installed
owner: null
ownerSource: null
version: 1.14.1
score: 60.63
dimensions:
  accessibility: 0.5
  api-design: 0.6857
  code-quality: 0.7186
  composition: 0.375
  dependencies: 1
  documentation: 0.5
  i18n: null
  performance: 0.5238
  resilience: 0.7576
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
  - input-documentation
  - keyboard-operability
  - required-input-defaults
  - simple-functions
  - ssr-compatibility
  - test-existence
  - tree-shakability
  - typed-inputs
similar:
  - react-component/input#es/ResizableTextArea.js:ResizableTextArea
  - react-component/cascader#es/Cascader.js:Cascader
  - mui/base-ui#accordion/root/AccordionRoot.mjs:AccordionRoot
  - mui/base-ui#checkbox-group/CheckboxGroup.mjs:CheckboxGroup
  - mui/base-ui#menu/radio-group/MenuRadioGroup.mjs:MenuRadioGroupPlain
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 6bf5e9c9e4fb
---

# Mentions

[← all components](../../README.md) · 60.6 · react · react-component/mentions

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Mentions
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Mentions"]{0.500, 1.000, 0.686, 0.500, 0.000, 0.524, 0.719, 1.000, 0.758, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 69%, below threshold |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 52%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 72% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 76% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: suffix, prefixCls, defaultValue, value, id, allowClear, onChange, classNames, styles, className, disabled, onClear. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 57 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: suffix, prefixCls, defaultValue, value, id, allowClear, onChange, classNames, styles, className, disabled, onClear. |
| Missing required inputs | Resilience & Error Handling | 27% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'suffix', 'value', 'id', 'allowClear', 'classNames', 'className', 'disabled', 'onClear', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 26% | The component delivers 281.4 KB of code from outside its repository, most of it from @rc-component/trigger, @rc-component/menu, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/Mentions.js:1` | `no-func-assign` | error | '_extends' is a function. |
| `es/Mentions.js:28` | `no-unused-vars` | error | Variable 'allowClear' is declared but never used. Unused variables should start with a '_'. |
| `es/Mentions.js:52` | `no-unused-vars` | error | Variable 'visible' is declared but never used. Unused variables should start with a '_'. |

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
└─ InternalMentions
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **InternalMentions** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [BaseInput](../react-component-input/rc-component-input-baseinput.md) | `@rc-component/input` | 58.0 |
| InternalMentions | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Mentions
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Mentions: [0.93, 0.50] radius: 8, color: #1a7f37
    ResizableTextArea: [0.82, 0.86]
    Cascader: [0.52, 0.81]
    AccordionRoot: [0.21, 0.83]
    CheckboxGroup: [0.19, 0.85]
    MenuRadioGroupPlain: [0.16, 0.85]
    ToggleGroup: [0.15, 0.59]
    SwitchRoot: [0.10, 0.90]
    TabsRoot: [0.08, 0.72]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [ResizableTextArea](../react-component-input/rc-component-input-resizabletextarea.md) |
| 0.30 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.32 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.32 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.33 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.33 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.33 | 1 | [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) |
| 0.33 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.33 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.33 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.34 | 1 | [ColorPicker · antd](../ant-design-ant-design/antd-colorpicker.md) |
| 0.34 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.34 | 1 | [Checkbox · @rc-component/checkbox](../react-component-checkbox/rc-component-checkbox-checkbox.md) |
| 0.34 | 1 | [RadioGroup · @base-ui/react](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.35 | 1 | [CheckboxRoot](../mui-base-ui/base-ui-react-checkboxroot.md) |
| 0.35 | 1 | [RadioGroup · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-radiogroup.md) |
| 0.36 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.36 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.36 | 1 | [ColorPicker · @rc-component/color-picker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.36 | 1 | [TextArea](../react-component-input/rc-component-input-textarea.md) |
| 0.37 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.37 | 1 | [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) |
| 0.38 | 1 | [Listbox](../tailwindlabs-headlessui/headlessui-react-listbox.md) |
| 0.38 | 1 | [NumberFieldRoot](../mui-base-ui/base-ui-react-numberfieldroot.md) |
| 0.38 | 1 | [Switch](../tailwindlabs-headlessui/headlessui-react-switch.md) |
| 0.38 | 1 | [TypedSelect](../react-component-select/rc-component-select-typedselect.md) |
| 0.39 | 1 | [OTPFieldRoot](../mui-base-ui/base-ui-react-otpfieldroot.md) |
| 0.39 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.39 | 1 | [MenuPopupPlain](../mui-base-ui/base-ui-react-menupopupplain.md) |
| 0.39 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.39 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.39 | 1 | [SelectItem](../mui-base-ui/base-ui-react-selectitem.md) |
| 0.39 | 1 | [Actions](../ant-design-x/ant-design-x-actions.md) |
| 0.39 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.39 | 1 | [PopoverPopup](../mui-base-ui/base-ui-react-popoverpopup.md) |
| 0.40 | 2 | [DialogPopup](../mui-base-ui/base-ui-react-dialogpopup.md), [DrawerPopup](../mui-base-ui/base-ui-react-drawerpopup.md) |
| 0.40 | 1 | [MenuCheckboxItem](../mui-base-ui/base-ui-react-menucheckboxitem.md) |
| 0.40 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.40 | 1 | [Checkbox · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/Mentions.js`
- Read on 2026-12-02
- Fingerprint `6bf5e9c9e4fb`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
