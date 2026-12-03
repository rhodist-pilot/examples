---
component: react-component/input#es/BaseInput.js:BaseInput
name: BaseInput
repository: react-component/input
origin: installed
owner: null
ownerSource: null
version: 1.4.2
score: 58.03
dimensions:
  accessibility: null
  api-design: 0.3333
  code-quality: 0.8125
  composition: 1
  dependencies: 1
  documentation: 0.2143
  i18n: null
  performance: 0.6667
  resilience: 0.3913
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - controlled-uncontrolled-support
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
  - mui/base-ui#tabs/tab/TabsTab.mjs:TabsTab
  - mui/base-ui#meter/root/MeterRoot.mjs:MeterRoot
  - mui/base-ui#progress/root/ProgressRoot.mjs:ProgressRoot
  - mui/base-ui#toast/description/ToastDescription.mjs:ToastDescription
  - mui/base-ui#toast/title/ToastTitle.mjs:ToastTitle
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: bed750851877
---

# BaseInput

[← all components](../../README.md) · 58.0 · react · react-component/input

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title BaseInput
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["BaseInput"]{1.000, 0.333, 0.214, 0.000, 0.667, 0.813, 1.000, 0.391, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 13 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 33%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 5 of 6 | 81% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 39%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 23 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: inputElement, children, prefixCls, prefix, suffix, addonBefore, addonAfter, className, style, disabled, readOnly, focused, triggerFocus, allowClear, value, handleReset, hidden, classes, classNames, dataAttrs, styles, components, onClear. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: inputElement, children, prefixCls, prefix, suffix, addonBefore, addonAfter, className, style, disabled, readOnly, focused, triggerFocus, allowClear, value, handleReset, hidden, classes, classNames, dataAttrs, styles, components, onClear. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Complexity | Code Quality | 25% | No function in the component is too complex to follow. | The most complex function scores 25 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Missing required inputs | Resilience & Error Handling | 39% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'inputElement', 'prefixCls', 'prefix', 'suffix', 'addonBefore', 'addonAfter', 'className', 'style', 'disabled', 'readOnly', 'focused', 'allowClear', 'value', 'hidden', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/BaseInput.js:1` | `no-func-assign` | error | '_extends' is a function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read what the component renders.** Rhodist could not work out from the source code what the component renders, usually because it is built in a way Rhodist cannot follow yet. The checks that look at what it renders are left out rather than passed. Left out: Semantic elements (Accessibility), Valid roles (Accessibility), Required annotations (Accessibility), Defined annotations (Accessibility), Annotation values (Accessibility), Exposed controls (Accessibility), Labels from the page (Accessibility), Keyboard operability (Accessibility), Focus management (Accessibility), Button names (Accessibility), Link names (Accessibility), Form field names (Accessibility), Image names (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

> [!WARNING]
>
> Rhodist could not work out what this component renders. Accessibility is left out of its score rather than scored, because every accessibility check looks at what the component renders.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) | 60.6 |
| [Input](rc-component-input-input.md) | 67.2 |
| [TextArea](rc-component-input-textarea.md) | 70.8 |

## How it compares

```mermaid
quadrantChart
    title BaseInput
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    BaseInput: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsTab: [0.82, 0.70]
    MeterRoot +1 tied: [0.68, 0.90]
    ToastDescription +1 tied: [0.40, 0.70]
    FilterDropdownInput: [0.32, 0.54]
    SliderValue: [0.31, 0.79]
    TabsPanel: [0.30, 0.74]
    AvatarImage: [0.18, 0.67]
    AccordionPanel +1 tied: [0.08, 0.54]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [TabsTab](../mui-base-ui/base-ui-react-tabstab.md) |
| 0.26 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.27 | 2 | [ToastDescription](../mui-base-ui/base-ui-react-toastdescription.md), [ToastTitle](../mui-base-ui/base-ui-react-toasttitle.md) |
| 0.27 | 1 | [FilterDropdownInput](../mui-base-ui/base-ui-react-filterdropdowninput.md) |
| 0.27 | 1 | [SliderValue](../mui-base-ui/base-ui-react-slidervalue.md) |
| 0.27 | 1 | [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) |
| 0.28 | 1 | [AvatarImage](../mui-base-ui/base-ui-react-avatarimage.md) |
| 0.28 | 2 | [AccordionPanel](../mui-base-ui/base-ui-react-accordionpanel.md), [CollapsiblePanel](../mui-base-ui/base-ui-react-collapsiblepanel.md) |
| 0.28 | 9 | [ComboboxEmpty](../mui-base-ui/base-ui-react-comboboxempty.md), [ComboboxStatus](../mui-base-ui/base-ui-react-comboboxstatus.md), [DialogViewport](../mui-base-ui/base-ui-react-dialogviewport.md), [MenuViewport](../mui-base-ui/base-ui-react-menuviewport.md), [MeterValue](../mui-base-ui/base-ui-react-metervalue.md), [PopoverViewport](../mui-base-ui/base-ui-react-popoverviewport.md) and 3 more |
| 0.28 | 1 | [AccordionTrigger](../mui-base-ui/base-ui-react-accordiontrigger.md) |
| 0.29 | 2 | [ComboboxTrigger](../mui-base-ui/base-ui-react-comboboxtrigger.md), [SelectTrigger](../mui-base-ui/base-ui-react-selecttrigger.md) |
| 0.29 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.29 | 4 | [FieldError](../mui-base-ui/base-ui-react-fielderror.md), [ItemIndicator](../mui-base-ui/base-ui-react-itemindicator.md), [OTPFieldInput](../mui-base-ui/base-ui-react-otpfieldinput.md), [SelectScrollArrow](../mui-base-ui/base-ui-react-selectscrollarrow.md) |
| 0.29 | 2 | [Button](../mui-base-ui/base-ui-react-button.md), [ComboboxClear](../mui-base-ui/base-ui-react-comboboxclear.md) |
| 0.29 | 1 | [SelectValue](../mui-base-ui/base-ui-react-selectvalue.md) |
| 0.30 | 4 | [DrawerSwipeArea](../mui-base-ui/base-ui-react-drawerswipearea.md), [FieldLabel](../mui-base-ui/base-ui-react-fieldlabel.md), [ToastAction](../mui-base-ui/base-ui-react-toastaction.md), [ToastClose](../mui-base-ui/base-ui-react-toastclose.md) |
| 0.30 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.30 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.30 | 1 | [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) |
| 0.30 | 2 | [CollapsibleTrigger](../mui-base-ui/base-ui-react-collapsibletrigger.md), [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/BaseInput.js`
- Read on 2026-12-02
- Fingerprint `bed750851877`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
