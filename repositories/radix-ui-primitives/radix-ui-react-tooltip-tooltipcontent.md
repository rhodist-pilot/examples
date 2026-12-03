---
component: radix-ui/primitives#packages/react/tooltip/src/tooltip.tsx:TooltipContent
name: TooltipContent
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.4.1
score: 65.03
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.8608
  composition: 0.375
  dependencies: 1
  documentation: 0.0714
  i18n: 0
  performance: 0.5
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - small-files
  - ssr-compatibility
  - state-coverage
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/dialog/src/dialog.tsx:DialogContent
  - radix-ui/primitives#packages/react/popover/src/popover.tsx:PopoverContent
  - radix-ui/primitives#packages/react/tooltip/src/tooltip.tsx:TooltipArrow
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/dialog/dialog.tsx:DialogBackdrop
  - radix-ui/primitives#packages/react/dialog/src/dialog.tsx:DialogOverlay
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: cb9a043fbac9
---

# TooltipContent

[← all components](../../README.md) · 65.0 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TooltipContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TooltipContent"]{1.000, 0.800, 0.071, 0.700, 0.500, 0.861, 1.000, 0.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 86% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeTooltip. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| File size | Code Quality | 42% | The component is small enough to read in one sitting. | The component is 651 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 54% | The component delivers 85.1 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, @floating-ui/react-dom. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/react/tooltip/src/tooltip.tsx:588` | `unicorn/no-useless-spread` | error | Using a spread operator here creates a new object unnecessarily. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Presence                    text from computed
├─ TooltipContentImpl       when context.disableHoverableContent is true
└─ TooltipContentHoverable  when context.disableHoverableContent is false
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Presence | `@radix-ui/react-presence` | _not audited_ |
| TooltipContentHoverable | — | _not audited_ |
| TooltipContentImpl | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title TooltipContent
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TooltipContent: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogContent +1 tied: [0.82, 0.56]
    TooltipArrow: [0.63, 0.61]
    DialogBackdrop: [0.35, 0.87]
    DialogOverlay: [0.33, 0.66]
    DialogPanel: [0.21, 0.87]
    OneTimePasswordFieldInput: [0.16, 0.45]
    PopoverAnchor +1 tied: [0.09, 0.67]
    DisclosurePanel: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.05 | 2 | [DialogContent](radix-ui-react-dialog-dialogcontent.md), [PopoverContent](radix-ui-react-popover-popovercontent.md) |
| 0.06 | 1 | [TooltipArrow](radix-ui-react-tooltip-tooltiparrow.md) |
| 0.07 | 1 | [DialogBackdrop](../tailwindlabs-headlessui/headlessui-react-dialogbackdrop.md) |
| 0.07 | 1 | [DialogOverlay](radix-ui-react-dialog-dialogoverlay.md) |
| 0.07 | 1 | [DialogPanel](../tailwindlabs-headlessui/headlessui-react-dialogpanel.md) |
| 0.07 | 1 | [OneTimePasswordFieldInput](radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) |
| 0.08 | 2 | [PopoverAnchor](radix-ui-react-popover-popoveranchor.md), [PopoverArrow](radix-ui-react-popover-popoverarrow.md) |
| 0.08 | 1 | [DisclosurePanel](../tailwindlabs-headlessui/headlessui-react-disclosurepanel.md) |
| 0.08 | 1 | [ToolbarToggleItem](radix-ui-react-toolbar-toolbartoggleitem.md) |
| 0.08 | 2 | [HoverCardContent](radix-ui-react-hover-card-hovercardcontent.md), [MenuRadioGroup](radix-ui-react-menu-menuradiogroup.md) |
| 0.09 | 1 | [Fieldset](../tailwindlabs-headlessui/headlessui-react-fieldset.md) |
| 0.09 | 1 | [CollapsibleContent](radix-ui-react-collapsible-collapsiblecontent.md) |
| 0.09 | 25 | [AlertDialogAction](radix-ui-react-alert-dialog-alertdialogaction.md), [AlertDialogCancel](radix-ui-react-alert-dialog-alertdialogcancel.md), [AlertDialogDescription](radix-ui-react-alert-dialog-alertdialogdescription.md), [AlertDialogOverlay](radix-ui-react-alert-dialog-alertdialogoverlay.md), [AlertDialogTitle](radix-ui-react-alert-dialog-alertdialogtitle.md), [AlertDialogTrigger](radix-ui-react-alert-dialog-alertdialogtrigger.md) and 19 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 25. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/tooltip/src/tooltip.tsx`
- Read on 2026-12-02
- Fingerprint `cb9a043fbac9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
