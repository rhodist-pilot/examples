---
component: radix-ui/primitives#packages/react/hover-card/src/hover-card.tsx:HoverCardTrigger
name: HoverCardTrigger
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.2.1
score: 70.63
dimensions:
  accessibility: 1
  api-design: 0.8
  code-quality: 0.9625
  composition: 0.375
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.8462
  resilience: 0
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - accessibility-tests
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - ssr-compatibility
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/toolbar/src/toolbar.tsx:ToolbarLink
  - radix-ui/primitives#packages/react/radio-group/src/radio-group.tsx:RadioGroupItemTrigger
  - radix-ui/primitives#packages/react/menubar/src/menubar.tsx:MenubarContent
  - radix-ui/primitives#packages/react/menu/src/menu.tsx:MenuSubContent
  - radix-ui/primitives#packages/react/toolbar/src/toolbar.tsx:ToolbarToggleItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b9ab444d53c9
---

# HoverCardTrigger

[← all components](../../README.md) · 70.6 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title HoverCardTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["HoverCardTrigger"]{1.000, 1.000, 0.800, 0.071, 0.400, 0.846, 0.963, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 85% |
| Code Quality | 0.08 | 70% | 8 of 8 | 96% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 10 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeHoverCard. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/react/hover-card/src/hover-card.tsx:361` | `unicorn/no-useless-spread` | error | Using a spread operator here creates a new object unnecessarily. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
PopperPrimitive.Anchor
└─ Primitive.a          onFocus onBlur
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| PopperPrimitive.Anchor | `@radix-ui/react-popper` | _not audited_ |
| Primitive.a | `@radix-ui/react-primitive` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title HoverCardTrigger
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    HoverCardTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    ToolbarLink: [0.82, 0.77]
    RadioGroupItemTrigger: [0.31, 0.71]
    MenubarContent: [0.26, 0.67]
    MenuSubContent: [0.22, 0.10]
    ToolbarToggleItem: [0.10, 0.64]
    HoverCardContent +1 tied: [0.09, 0.11]
    OneTimePasswordFieldInput: [0.09, 0.31]
    AlertDialogAction +31 tied: [0.08, 0.53]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.01 | 1 | [ToolbarLink](radix-ui-react-toolbar-toolbarlink.md) |
| 0.13 | 1 | [RadioGroupItemTrigger](radix-ui-react-radio-group-radiogroupitemtrigger.md) |
| 0.14 | 1 | [MenubarContent](radix-ui-react-menubar-menubarcontent.md) |
| 0.15 | 1 | [MenuSubContent](radix-ui-react-menu-menusubcontent.md) |
| 0.17 | 1 | [ToolbarToggleItem](radix-ui-react-toolbar-toolbartoggleitem.md) |
| 0.17 | 2 | [HoverCardContent](radix-ui-react-hover-card-hovercardcontent.md), [MenuRadioGroup](radix-ui-react-menu-menuradiogroup.md) |
| 0.18 | 1 | [OneTimePasswordFieldInput](radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) |
| 0.18 | 32 | [AlertDialogAction](radix-ui-react-alert-dialog-alertdialogaction.md), [AlertDialogCancel](radix-ui-react-alert-dialog-alertdialogcancel.md), [AlertDialogDescription](radix-ui-react-alert-dialog-alertdialogdescription.md), [AlertDialogOverlay](radix-ui-react-alert-dialog-alertdialogoverlay.md), [AlertDialogTitle](radix-ui-react-alert-dialog-alertdialogtitle.md), [AlertDialogTrigger](radix-ui-react-alert-dialog-alertdialogtrigger.md) and 26 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 32. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/hover-card/src/hover-card.tsx`
- Read on 2026-12-02
- Fingerprint `b9ab444d53c9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
