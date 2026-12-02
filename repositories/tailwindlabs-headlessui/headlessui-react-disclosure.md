---
component: tailwindlabs/headlessui#packages/@headlessui-react/src/components/disclosure/disclosure.tsx:Disclosure
name: Disclosure
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 2.2.10
score: 77.33
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.8536
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: 1
  performance: 0.8572
  resilience: 1
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - input-documentation
  - simple-functions
  - state-coverage
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/dialog/dialog.tsx:Dialog
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/tooltip/tooltip.tsx:Tooltip
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/popover/popover.tsx:Popover
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/menu/menu.tsx:Menu
  - radix-ui/primitives#packages/react/accordion/src/accordion.tsx:Accordion
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: d2d5848b56f6
---

# Disclosure

[← all components](../../README.md) · 77.3 · react · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Disclosure
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Disclosure"]{1.000, 0.600, 0.071, 0.740, 0.857, 0.854, 1.000, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 5 of 6 | 85% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: defaultOpen. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: defaultOpen. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Complexity | Code Quality | 60% | No function in the component is too complex to follow. | The most complex function scores 18 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 33% | Raw bundle is 36063 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
DisclosureContext.Provider
└─ DisclosureAPIContext.Provider
   └─ CloseProvider
      └─ OpenClosedProvider       text from i18n
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [CloseProvider](headlessui-react-closeprovider.md) | `../../internal/close-provider` | 59.4 |
| DisclosureAPIContext.Provider | — | _not audited_ |
| DisclosureContext.Provider | — | _not audited_ |
| [OpenClosedProvider](headlessui-react-openclosedprovider.md) | `../../internal/open-closed` | 68.2 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Home](playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) | 49.8 |

## How it compares

```mermaid
quadrantChart
    title Disclosure
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Disclosure: [0.93, 0.50] radius: 8, color: #1a7f37
    Dialog · headlessui/react: [0.82, 0.41]
    Tooltip · headlessui/react: [0.55, 0.10]
    Popover · headlessui/react: [0.50, 0.32]
    Menu: [0.35, 0.41]
    Accordion: [0.26, 0.13]
    RadioGroupItem: [0.12, 0.33]
    Avatar: [0.10, 0.26]
    NzTreeView: [0.08, 0.42]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [Dialog · @headlessui/react](headlessui-react-dialog.md) |
| 0.19 | 1 | [Tooltip · @headlessui/react](headlessui-react-tooltip.md) |
| 0.19 | 1 | [Popover · @headlessui/react](headlessui-react-popover.md) |
| 0.21 | 1 | [Menu](headlessui-react-menu.md) |
| 0.22 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.24 | 1 | [RadioGroupItem](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitem.md) |
| 0.24 | 1 | [Avatar](../radix-ui-primitives/radix-ui-react-avatar-avatar.md) |
| 0.25 | 1 | [NzTreeView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.25 | 1 | [AlertDialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |
| 0.25 | 1 | [DisclosurePanel](headlessui-react-disclosurepanel.md) |
| 0.25 | 1 | [Collapsible](../radix-ui-primitives/radix-ui-react-collapsible-collapsible.md) |
| 0.25 | 1 | [Menubar](../radix-ui-primitives/radix-ui-react-menubar-menubar.md) |
| 0.25 | 2 | [DialogContent](../radix-ui-primitives/radix-ui-react-dialog-dialogcontent.md), [PopoverContent](../radix-ui-primitives/radix-ui-react-popover-popovercontent.md) |
| 0.26 | 1 | [DialogOverlay](../radix-ui-primitives/radix-ui-react-dialog-dialogoverlay.md) |
| 0.26 | 1 | [RadioGroupOption](headlessui-react-radiogroupoption.md) |
| 0.26 | 1 | [Popover · @radix-ui/react-popover](../radix-ui-primitives/radix-ui-react-popover-popover.md) |
| 0.26 | 1 | [TooltipContent](../radix-ui-primitives/radix-ui-react-tooltip-tooltipcontent.md) |
| 0.26 | 1 | [Table](../ant-design-ant-design/antd-table.md) |
| 0.26 | 1 | [Tooltip · @radix-ui/react-tooltip](../radix-ui-primitives/radix-ui-react-tooltip-tooltip.md) |
| 0.26 | 1 | [Toast](../radix-ui-primitives/radix-ui-react-toast-toast.md) |
| 0.26 | 1 | [Toolbar](../radix-ui-primitives/radix-ui-react-toolbar-toolbar.md) |
| 0.27 | 1 | [Dialog · @radix-ui/react-dialog](../radix-ui-primitives/radix-ui-react-dialog-dialog.md) |
| 0.27 | 1 | [Typography](../ant-design-ant-design/antd-typography.md) |
| 0.27 | 2 | [PopoverAnchor](../radix-ui-primitives/radix-ui-react-popover-popoveranchor.md), [PopoverArrow](../radix-ui-primitives/radix-ui-react-popover-popoverarrow.md) |
| 0.27 | 1 | [DialogBackdrop](headlessui-react-dialogbackdrop.md) |
| 0.27 | 1 | [DialogPanel](headlessui-react-dialogpanel.md) |
| 0.27 | 1 | [Field](headlessui-react-field.md) |
| 0.27 | 1 | [TooltipArrow](../radix-ui-primitives/radix-ui-react-tooltip-tooltiparrow.md) |
| 0.27 | 1 | [Portal](headlessui-react-portal.md) |
| 0.27 | 1 | [SliderThumb](../radix-ui-primitives/radix-ui-react-slider-sliderthumb.md) |
| 0.27 | 1 | [MenuContent](../radix-ui-primitives/radix-ui-react-menu-menucontent.md) |
| 0.28 | 1 | [Fieldset](headlessui-react-fieldset.md) |
| 0.28 | 1 | [MenuItem](headlessui-react-menuitem.md) |
| 0.28 | 1 | [Tabs](../radix-ui-primitives/radix-ui-react-tabs-tabs.md) |
| 0.28 | 1 | [NzLayout](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlayout.md) |
| 0.28 | 1 | [PopoverGroup](headlessui-react-popovergroup.md) |
| 0.28 | 1 | [RovingFocusGroup](../radix-ui-primitives/radix-ui-react-roving-focus-rovingfocusgroup.md) |
| 0.28 | 1 | [OneTimePasswordFieldInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-react/src/components/disclosure/disclosure.tsx`
- Read on 2026-12-02
- Fingerprint `d2d5848b56f6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
