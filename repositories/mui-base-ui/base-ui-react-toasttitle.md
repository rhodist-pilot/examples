---
component: mui/base-ui#toast/title/ToastTitle.mjs:ToastTitle
name: ToastTitle
repository: mui/base-ui
origin: installed
owner: MUI Team
ownerSource: manifest
version: 1.9.0
score: 63.04
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.2143
  i18n: null
  performance: 0.8572
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 8
failing:
  - component-description
  - edge-case-coverage
  - input-documentation
  - required-input-defaults
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - mui/base-ui#toast/description/ToastDescription.mjs:ToastDescription
  - mui/base-ui#slider/value/SliderValue.mjs:SliderValue
  - mui/base-ui#combobox/empty/ComboboxEmpty.mjs:ComboboxEmpty
  - mui/base-ui#combobox/status/ComboboxStatus.mjs:ComboboxStatus
  - mui/base-ui#dialog/viewport/DialogViewport.mjs:DialogViewport
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 78166fdca479
---

# ToastTitle

[← all components](../../README.md) · 63.0 · react · mui/base-ui

**Author:** `MUI Team` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title ToastTitle
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ToastTitle"]{1.000, 0.600, 0.214, 0.000, 0.857, 1.000, 1.000, 0.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render, className, style, id, children. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'render', 'className', 'style', 'id', 'children', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: render, className, style, id, children. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `toast/title/ToastTitle.mjs:15` | `no-unused-vars` | error | Variable 'render' is declared but never used. Unused variables should start with a '_'. |
| `toast/title/ToastTitle.mjs:16` | `no-unused-vars` | error | Variable 'className' is declared but never used. Unused variables should start with a '_'. |
| `toast/title/ToastTitle.mjs:17` | `no-unused-vars` | error | Variable 'style' is declared but never used. Unused variables should start with a '_'. |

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

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [ToastDescription](base-ui-react-toastdescription.md) | identical |

## How it compares

```mermaid
quadrantChart
    title ToastTitle
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ToastTitle +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    SliderValue: [0.82, 0.90]
    ComboboxEmpty +8 tied: [0.81, 0.70]
    SelectValue: [0.12, 0.50]
    FieldError +3 tied: [0.10, 0.16]
    ComboboxGroupLabel +10 tied: [0.09, 0.27]
    DrawerSwipeArea +3 tied: [0.09, 0.77]
    AccordionPanel +1 tied: [0.08, 0.14]
    AccordionTrigger: [0.08, 0.73]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [ToastDescription](base-ui-react-toastdescription.md) |
| 0.02 | 1 | [SliderValue](base-ui-react-slidervalue.md) |
| 0.02 | 9 | [ComboboxEmpty](base-ui-react-comboboxempty.md), [ComboboxStatus](base-ui-react-comboboxstatus.md), [DialogViewport](base-ui-react-dialogviewport.md), [MenuViewport](base-ui-react-menuviewport.md), [MeterValue](base-ui-react-metervalue.md), [PopoverViewport](base-ui-react-popoverviewport.md) and 3 more |
| 0.12 | 1 | [SelectValue](base-ui-react-selectvalue.md) |
| 0.12 | 4 | [FieldError](base-ui-react-fielderror.md), [ItemIndicator](base-ui-react-itemindicator.md), [OTPFieldInput](base-ui-react-otpfieldinput.md), [SelectScrollArrow](base-ui-react-selectscrollarrow.md) |
| 0.12 | 11 | [ComboboxGroupLabel](base-ui-react-comboboxgrouplabel.md), [DialogDescription](base-ui-react-dialogdescription.md), [DialogTitle](base-ui-react-dialogtitle.md), [FieldDescription](base-ui-react-fielddescription.md), [FieldsetLegend](base-ui-react-fieldsetlegend.md), [FilterDropdownList](base-ui-react-filterdropdownlist.md) and 5 more |
| 0.12 | 4 | [DrawerSwipeArea](base-ui-react-drawerswipearea.md), [FieldLabel](base-ui-react-fieldlabel.md), [ToastAction](base-ui-react-toastaction.md), [ToastClose](base-ui-react-toastclose.md) |
| 0.13 | 2 | [AccordionPanel](base-ui-react-accordionpanel.md), [CollapsiblePanel](base-ui-react-collapsiblepanel.md) |
| 0.13 | 1 | [AccordionTrigger](base-ui-react-accordiontrigger.md) |
| 0.13 | 6 | [AvatarFallback](base-ui-react-avatarfallback.md), [CheckboxIndicator](base-ui-react-checkboxindicator.md), [DialogBackdrop](base-ui-react-dialogbackdrop.md), [DrawerBackdrop](base-ui-react-drawerbackdrop.md), [ListboxSeparator](base-ui-react-listboxseparator.md), [MenuCheckboxItemIndicator](base-ui-react-menucheckboxitemindicator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 11. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `toast/title/ToastTitle.mjs`
- Read on 2026-12-02
- Fingerprint `78166fdca479`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
