---
component: mui/base-ui#slider/thumb/SliderThumb.mjs:SliderThumb
name: SliderThumb
repository: mui/base-ui
origin: installed
owner: MUI Team
ownerSource: manifest
version: 1.9.0
score: 61.47
dimensions:
  accessibility: null
  api-design: 0.5333
  code-quality: 0.6458
  composition: 1
  dependencies: 1
  documentation: 0.4286
  i18n: 0
  performance: 0.8572
  resilience: 0.6667
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - edge-case-coverage
  - few-inputs
  - import-hygiene
  - input-documentation
  - locale-aware-formatting
  - required-input-defaults
  - simple-functions
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - react-component/input#es/BaseInput.js:BaseInput
  - mui/base-ui#avatar/image/AvatarImage.mjs:AvatarImage
  - storybookjs/storybook#dist/components/index.js:Link2
  - react-component/tooltip#es/Tooltip.js:Tooltip
  - mui/base-ui#toast/description/ToastDescription.mjs:ToastDescription
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 259daf334fb6
---

# SliderThumb

[← all components](../../README.md) · 61.5 · react · mui/base-ui

**Author:** `MUI Team` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title SliderThumb
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SliderThumb"]{1.000, 0.533, 0.429, 0.000, 0.857, 0.646, 1.000, 0.000, 0.667, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 13 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 53%, below threshold |
| Documentation | 0.10 | 70% | 3 of 6 | 43%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 4 of 6 | 65%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 67% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render, children, className, aria-describedby, aria-label, aria-labelledby, aria-valuetext, disabled, getAriaLabel, getAriaValueText, id, index, inputRef, onBlur, onFocus, onKeyDown, tabIndex, style. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'render', 'children', 'className', 'aria-describedby', 'aria-label', 'aria-labelledby', 'aria-valuetext', 'getAriaLabel', 'getAriaValueText', 'id', 'index', 'inputRef', 'onBlur', 'onFocus', 'onKeyDown', 'tabIndex', 'style', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 79 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: render, children, className, aria-describedby, aria-label, aria-labelledby, aria-valuetext, disabled, getAriaLabel, getAriaValueText, id, index, inputRef, onBlur, onFocus, onKeyDown, tabIndex, style. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input count | API Design | 20% | The component takes few enough inputs to be understood at a glance. | The component takes 18 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 9 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `slider/thumb/SliderThumb.mjs:58` | `no-unused-vars` | error | Variable 'render' is declared but never used. Unused variables should start with a '_'. |
| `slider/thumb/SliderThumb.mjs:60` | `no-unused-vars` | error | Variable 'className' is declared but never used. Unused variables should start with a '_'. |
| `slider/thumb/SliderThumb.mjs:75` | `no-unused-vars` | error | Variable 'style' is declared but never used. Unused variables should start with a '_'. |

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

## How it compares

```mermaid
quadrantChart
    title SliderThumb
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SliderThumb: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseInput: [0.82, 0.32]
    AvatarImage: [0.69, 0.61]
    Link2: [0.38, 0.19]
    Tooltip: [0.29, 0.90]
    ToastDescription +1 tied: [0.17, 0.65]
    Form: [0.17, 0.77]
    SliderValue: [0.13, 0.80]
    FilterDropdownInput: [0.08, 0.39]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [BaseInput](../react-component-input/rc-component-input-baseinput.md) |
| 0.33 | 1 | [AvatarImage](base-ui-react-avatarimage.md) |
| 0.35 | 1 | [Link2](../storybookjs-storybook/storybook-link2.md) |
| 0.35 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.36 | 2 | [ToastDescription](base-ui-react-toastdescription.md), [ToastTitle](base-ui-react-toasttitle.md) |
| 0.36 | 1 | [Form](base-ui-react-form.md) |
| 0.36 | 1 | [SliderValue](base-ui-react-slidervalue.md) |
| 0.36 | 1 | [FilterDropdownInput](base-ui-react-filterdropdowninput.md) |
| 0.36 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.36 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.37 | 9 | [ComboboxEmpty](base-ui-react-comboboxempty.md), [ComboboxStatus](base-ui-react-comboboxstatus.md), [DialogViewport](base-ui-react-dialogviewport.md), [MenuViewport](base-ui-react-menuviewport.md), [MeterValue](base-ui-react-metervalue.md), [PopoverViewport](base-ui-react-popoverviewport.md) and 3 more |
| 0.37 | 2 | [AccordionPanel](base-ui-react-accordionpanel.md), [CollapsiblePanel](base-ui-react-collapsiblepanel.md) |
| 0.37 | 1 | [AccordionTrigger](base-ui-react-accordiontrigger.md) |
| 0.37 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.37 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.37 | 2 | [ComboboxTrigger](base-ui-react-comboboxtrigger.md), [SelectTrigger](base-ui-react-selecttrigger.md) |
| 0.37 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.37 | 4 | [FieldError](base-ui-react-fielderror.md), [ItemIndicator](base-ui-react-itemindicator.md), [OTPFieldInput](base-ui-react-otpfieldinput.md), [SelectScrollArrow](base-ui-react-selectscrollarrow.md) |
| 0.37 | 2 | [Button](base-ui-react-button.md), [ComboboxClear](base-ui-react-comboboxclear.md) |
| 0.38 | 2 | [Stepper.DecrementButton](../leboncoin-spark-web/spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](../leboncoin-spark-web/spark-ui-components-stepper-incrementbutton.md) |
| 0.38 | 1 | [SelectValue](base-ui-react-selectvalue.md) |
| 0.38 | 3 | [DrawerSwipeArea](base-ui-react-drawerswipearea.md), [FieldLabel](base-ui-react-fieldlabel.md), [ToastAction](base-ui-react-toastaction.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `slider/thumb/SliderThumb.mjs`
- Read on 2026-12-02
- Fingerprint `259daf334fb6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
