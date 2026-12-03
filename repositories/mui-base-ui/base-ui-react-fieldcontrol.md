---
component: mui/base-ui#field/control/FieldControl.mjs:FieldControl
name: FieldControl
repository: mui/base-ui
origin: installed
owner: MUI Team
ownerSource: manifest
version: 1.9.0
score: 66.46
dimensions:
  accessibility: null
  api-design: 0.7143
  code-quality: 0.7292
  composition: 0.75
  dependencies: 1
  documentation: 0.4286
  i18n: null
  performance: 0.8572
  resilience: 0.7083
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - required-input-defaults
  - simple-functions
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - mui/base-ui#checkbox-group/CheckboxGroup.mjs:CheckboxGroup
  - mui/base-ui#toggle-group/ToggleGroup.mjs:ToggleGroup
  - mui/base-ui#accordion/root/AccordionRoot.mjs:AccordionRoot
  - mui/base-ui#menu/radio-group/MenuRadioGroup.mjs:MenuRadioGroupPlain
  - mui/base-ui#tabs/root/TabsRoot.mjs:TabsRoot
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: d2ca94275911
---

# FieldControl

[← all components](../../README.md) · 66.5 · react · mui/base-ui

**Author:** `MUI Team` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title FieldControl
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["FieldControl"]{1.000, 0.714, 0.429, 0.000, 0.857, 0.729, 1.000, 0.708, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 71% |
| Documentation | 0.10 | 70% | 3 of 6 | 43%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 4 of 6 | 73% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 71% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render, className, id, name, value, disabled, onValueChange, defaultValue, autoFocus, style. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: render, className, id, name, value, disabled, onValueChange, defaultValue, autoFocus, style. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 13% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'render', 'className', 'id', 'name', 'value', 'defaultValue', 'style', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Complexity | Code Quality | 25% | No function in the component is too complex to follow. | The most complex function scores 25 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `field/control/FieldControl.mjs:30` | `no-unused-vars` | error | Variable 'render' is declared but never used. Unused variables should start with a '_'. |
| `field/control/FieldControl.mjs:31` | `no-unused-vars` | error | Variable 'className' is declared but never used. Unused variables should start with a '_'. |
| `field/control/FieldControl.mjs:39` | `no-unused-vars` | error | Variable 'style' is declared but never used. Unused variables should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

No elements. Rhodist read the component, and it renders nothing itself, like a provider or a component that only adds behavior.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title FieldControl
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FieldControl: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxGroup: [0.82, 0.53]
    ToggleGroup: [0.70, 0.28]
    AccordionRoot: [0.70, 0.52]
    MenuRadioGroupPlain: [0.69, 0.53]
    TabsRoot: [0.62, 0.40]
    RadioGroup: [0.33, 0.10]
    TabsTab: [0.19, 0.38]
    TabsPanel: [0.08, 0.45]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [CheckboxGroup](base-ui-react-checkboxgroup.md) |
| 0.18 | 1 | [ToggleGroup](base-ui-react-togglegroup.md) |
| 0.18 | 1 | [AccordionRoot](base-ui-react-accordionroot.md) |
| 0.18 | 1 | [MenuRadioGroupPlain](base-ui-react-menuradiogroupplain.md) |
| 0.19 | 1 | [TabsRoot](base-ui-react-tabsroot.md) |
| 0.22 | 1 | [RadioGroup](base-ui-react-radiogroup.md) |
| 0.23 | 1 | [TabsTab](base-ui-react-tabstab.md) |
| 0.25 | 1 | [TabsPanel](base-ui-react-tabspanel.md) |
| 0.25 | 1 | [CollapsibleRoot](base-ui-react-collapsibleroot.md) |
| 0.26 | 1 | [FilterDropdownInput](base-ui-react-filterdropdowninput.md) |
| 0.27 | 2 | [AccordionPanel](base-ui-react-accordionpanel.md), [CollapsiblePanel](base-ui-react-collapsiblepanel.md) |
| 0.27 | 1 | [AccordionTrigger](base-ui-react-accordiontrigger.md) |
| 0.27 | 1 | [AvatarImage](base-ui-react-avatarimage.md) |
| 0.27 | 2 | [ComboboxTrigger](base-ui-react-comboboxtrigger.md), [SelectTrigger](base-ui-react-selecttrigger.md) |
| 0.27 | 1 | [SliderRoot](base-ui-react-sliderroot.md) |
| 0.27 | 4 | [FieldError](base-ui-react-fielderror.md), [ItemIndicator](base-ui-react-itemindicator.md), [OTPFieldInput](base-ui-react-otpfieldinput.md), [SelectScrollArrow](base-ui-react-selectscrollarrow.md) |
| 0.27 | 2 | [Button](base-ui-react-button.md), [ComboboxClear](base-ui-react-comboboxclear.md) |
| 0.27 | 4 | [DrawerSwipeArea](base-ui-react-drawerswipearea.md), [FieldLabel](base-ui-react-fieldlabel.md), [ToastAction](base-ui-react-toastaction.md), [ToastClose](base-ui-react-toastclose.md) |
| 0.28 | 5 | [CollapsibleTrigger](base-ui-react-collapsibletrigger.md), [ComboboxChipRemove](base-ui-react-comboboxchipremove.md), [DialogClose](base-ui-react-dialogclose.md), [FilterDropdownClear](base-ui-react-filterdropdownclear.md), [PopoverClose](base-ui-react-popoverclose.md) |
| 0.28 | 8 | [ComboboxGroupLabel](base-ui-react-comboboxgrouplabel.md), [DialogDescription](base-ui-react-dialogdescription.md), [DialogTitle](base-ui-react-dialogtitle.md), [FieldDescription](base-ui-react-fielddescription.md), [FieldsetLegend](base-ui-react-fieldsetlegend.md), [FilterDropdownList](base-ui-react-filterdropdownlist.md) and 2 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `field/control/FieldControl.mjs`
- Read on 2026-12-02
- Fingerprint `d2ca94275911`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
