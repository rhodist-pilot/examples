---
component: mui/base-ui#select/scroll-arrow/SelectScrollArrow.mjs:SelectScrollArrow
name: SelectScrollArrow
repository: mui/base-ui
origin: installed
owner: MUI Team
ownerSource: manifest
version: 1.9.0
score: 58.89
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.8042
  composition: 0.75
  dependencies: 1
  documentation: 0.2143
  i18n: null
  performance: 0.8572
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - component-description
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
  - mui/base-ui#field/error/FieldError.mjs:FieldError
  - mui/base-ui#utils/ItemIndicator.mjs:ItemIndicator
  - mui/base-ui#otp-field/input/OTPFieldInput.mjs:OTPFieldInput
  - mui/base-ui#drawer/swipe-area/DrawerSwipeArea.mjs:DrawerSwipeArea
  - mui/base-ui#field/label/FieldLabel.mjs:FieldLabel
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: "929333367686"
---

# SelectScrollArrow

[← all components](../../README.md) · 58.9 · react · mui/base-ui

**Author:** `MUI Team` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title SelectScrollArrow
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SelectScrollArrow"]{1.000, 0.500, 0.214, 0.000, 0.857, 0.804, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 50%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 4 of 6 | 80% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render, className, style, direction, keepMounted. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'render', 'className', 'style', 'direction', 'keepMounted', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: render, className, style, direction, keepMounted. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Complexity | Code Quality | 55% | No function in the component is too complex to follow. | The most complex function scores 19 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `select/scroll-arrow/SelectScrollArrow.mjs:19` | `no-unused-vars` | error | Variable 'render' is declared but never used. Unused variables should start with a '_'. |
| `select/scroll-arrow/SelectScrollArrow.mjs:20` | `no-unused-vars` | error | Variable 'className' is declared but never used. Unused variables should start with a '_'. |
| `select/scroll-arrow/SelectScrollArrow.mjs:21` | `no-unused-vars` | error | Variable 'style' is declared but never used. Unused variables should start with a '_'. |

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

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SelectScrollDownArrow](base-ui-react-selectscrolldownarrow.md) | 74.3 |
| [SelectScrollUpArrow](base-ui-react-selectscrolluparrow.md) | 74.3 |

## Measures the same as

Rhodist measured this component as identical to 3 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [FieldError](base-ui-react-fielderror.md) | identical |
| [ItemIndicator](base-ui-react-itemindicator.md) | identical |
| [OTPFieldInput](base-ui-react-otpfieldinput.md) | identical |

Where Rhodist could not read what a component renders, the match is based on the rest — its inputs, styles and package — so it means less.

## How it compares

```mermaid
quadrantChart
    title SelectScrollArrow
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SelectScrollArrow +3 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    DrawerSwipeArea +3 tied: [0.82, 0.87]
    ComboboxGroupLabel +10 tied: [0.80, 0.60]
    AccordionPanel +1 tied: [0.80, 0.52]
    AccordionTrigger: [0.77, 0.84]
    AvatarFallback +8 tied: [0.32, 0.90]
    ComboboxTrigger +1 tied: [0.27, 0.74]
    CollapsibleTrigger +4 tied: [0.13, 0.89]
    AccordionHeader +2 tied: [0.08, 0.60]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 3 | [FieldError](base-ui-react-fielderror.md), [ItemIndicator](base-ui-react-itemindicator.md), [OTPFieldInput](base-ui-react-otpfieldinput.md) |
| 0.02 | 4 | [DrawerSwipeArea](base-ui-react-drawerswipearea.md), [FieldLabel](base-ui-react-fieldlabel.md), [ToastAction](base-ui-react-toastaction.md), [ToastClose](base-ui-react-toastclose.md) |
| 0.02 | 11 | [ComboboxGroupLabel](base-ui-react-comboboxgrouplabel.md), [DialogDescription](base-ui-react-dialogdescription.md), [DialogTitle](base-ui-react-dialogtitle.md), [FieldDescription](base-ui-react-fielddescription.md), [FieldsetLegend](base-ui-react-fieldsetlegend.md), [FilterDropdownList](base-ui-react-filterdropdownlist.md) and 5 more |
| 0.02 | 2 | [AccordionPanel](base-ui-react-accordionpanel.md), [CollapsiblePanel](base-ui-react-collapsiblepanel.md) |
| 0.02 | 1 | [AccordionTrigger](base-ui-react-accordiontrigger.md) |
| 0.04 | 9 | [AvatarFallback](base-ui-react-avatarfallback.md), [CheckboxIndicator](base-ui-react-checkboxindicator.md), [DialogBackdrop](base-ui-react-dialogbackdrop.md), [DrawerBackdrop](base-ui-react-drawerbackdrop.md), [ListboxSeparator](base-ui-react-listboxseparator.md), [MenuCheckboxItemIndicator](base-ui-react-menucheckboxitemindicator.md) and 3 more |
| 0.04 | 2 | [ComboboxTrigger](base-ui-react-comboboxtrigger.md), [SelectTrigger](base-ui-react-selecttrigger.md) |
| 0.04 | 5 | [CollapsibleTrigger](base-ui-react-collapsibletrigger.md), [ComboboxChipRemove](base-ui-react-comboboxchipremove.md), [DialogClose](base-ui-react-dialogclose.md), [FilterDropdownClear](base-ui-react-filterdropdownclear.md), [PopoverClose](base-ui-react-popoverclose.md) |
| 0.04 | 3 | [AccordionHeader](base-ui-react-accordionheader.md), [ComboboxArrow](base-ui-react-comboboxarrow.md), [ComboboxBackdrop](base-ui-react-comboboxbackdrop.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 11. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `select/scroll-arrow/SelectScrollArrow.mjs`
- Read on 2026-12-02
- Fingerprint `929333367686`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
