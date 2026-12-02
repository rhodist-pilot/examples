---
component: tailwindlabs/headlessui#packages/@headlessui-react/src/components/dialog/dialog.tsx:DialogBackdrop
name: DialogBackdrop
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 2.2.10
score: 74.67
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.8423
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: 1
  performance: 0.4274
  resilience: 1
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - input-documentation
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/dialog/dialog.tsx:DialogPanel
  - radix-ui/primitives#packages/react/tooltip/src/tooltip.tsx:TooltipArrow
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/disclosure/disclosure.tsx:DisclosurePanel
  - radix-ui/primitives#packages/react/tooltip/src/tooltip.tsx:TooltipContent
  - radix-ui/primitives#packages/react/popover/src/popover.tsx:PopoverAnchor
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 6ebe58d73f62
---

# DialogBackdrop

[← all components](../../README.md) · 74.7 · react · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DialogBackdrop
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DialogBackdrop"]{1.000, 0.600, 0.071, 0.740, 0.427, 0.842, 1.000, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 3 of 5 | 43%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 84% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: transition. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 103025 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: transition. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Compressed bundle size | Performance | 6% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 14728 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow. |
| Complexity | Code Quality | 20% | No function in the component is too complex to follow. | The most complex function scores 26 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Wrapper  text from i18n
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Home](playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) | 51.6 |

## How it compares

```mermaid
quadrantChart
    title DialogBackdrop
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DialogBackdrop: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogPanel: [0.82, 0.50]
    TooltipArrow: [0.49, 0.29]
    DisclosurePanel: [0.26, 0.62]
    TooltipContent: [0.23, 0.10]
    PopoverAnchor +1 tied: [0.20, 0.39]
    DialogOverlay: [0.12, 0.39]
    Fieldset: [0.08, 0.66]
    MenuItem: [0.08, 0.41]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.02 | 1 | [DialogPanel](headlessui-react-dialogpanel.md) |
| 0.05 | 1 | [TooltipArrow](../radix-ui-primitives/radix-ui-react-tooltip-tooltiparrow.md) |
| 0.07 | 1 | [DisclosurePanel](headlessui-react-disclosurepanel.md) |
| 0.07 | 1 | [TooltipContent](../radix-ui-primitives/radix-ui-react-tooltip-tooltipcontent.md) |
| 0.07 | 2 | [PopoverAnchor](../radix-ui-primitives/radix-ui-react-popover-popoveranchor.md), [PopoverArrow](../radix-ui-primitives/radix-ui-react-popover-popoverarrow.md) |
| 0.08 | 1 | [DialogOverlay](../radix-ui-primitives/radix-ui-react-dialog-dialogoverlay.md) |
| 0.08 | 1 | [Fieldset](headlessui-react-fieldset.md) |
| 0.08 | 1 | [MenuItem](headlessui-react-menuitem.md) |
| 0.08 | 1 | [CollapsibleContent](../radix-ui-primitives/radix-ui-react-collapsible-collapsiblecontent.md) |
| 0.08 | 30 | [AlertDialogAction](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogaction.md), [AlertDialogCancel](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md), [AlertDialogDescription](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md), [AlertDialogOverlay](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogoverlay.md), [AlertDialogTitle](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogtitle.md), [AlertDialogTrigger](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) and 24 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 30. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-react/src/components/dialog/dialog.tsx`
- Read on 2026-12-02
- Fingerprint `6ebe58d73f62`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
