---
component: tailwindlabs/headlessui#packages/@headlessui-react/src/components/tabs/tabs.tsx:TabGroup
name: TabGroup
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 2.2.10
score: 72.81
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 0.8319
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: 0
  performance: 0.8633
  resilience: 1
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - input-documentation
  - simple-functions
  - small-files
  - state-coverage
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/popover/popover.tsx:PopoverPanel
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/listbox/listbox.tsx:ListboxSelectedOption
  - radix-ui/primitives#packages/react/menu/src/menu.tsx:MenuSubContent
  - radix-ui/primitives#packages/react/radio-group/src/radio-group.tsx:RadioGroupItemTrigger
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/listbox/listbox.tsx:ListboxOptions
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5145993fa3a5
---

# TabGroup

[← all components](../../README.md) · 72.8 · react · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TabGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TabGroup"]{1.000, 0.667, 0.071, 0.800, 0.863, 0.832, 1.000, 0.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 5 of 5 | 86% |
| Code Quality | 0.08 | 70% | 6 of 8 | 83% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 2 of 2 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: defaultIndex, vertical, manual, onChange, selectedIndex. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: defaultIndex, vertical, manual, onChange, selectedIndex. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| File size | Code Quality | 53% | The component is small enough to read in one sitting. | The component is 580 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Complexity | Code Quality | 55% | No function in the component is too complex to follow. | The most complex function scores 19 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/@headlessui-react/src/components/tabs/tabs.tsx:299` | `react/exhaustive-deps` | error | React Hook useMemo has missing dependencies: 'change', 'registerTab', and 'registerPanel' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 4 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
StableCollection
└─ TabsActionsContext.Provider
   └─ TabsDataContext.Provider  text from computed
      └─ FocusSentinel          when tabsData.tabs is empty  ·  onFocus
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [FocusSentinel](headlessui-react-focussentinel.md) | `../../internal/focus-sentinel` | 63.5 |
| [StableCollection](headlessui-react-stablecollection.md) | `../../utils/stable-collection` | 70.9 |
| TabsActionsContext.Provider | — | _not audited_ |
| TabsDataContext.Provider | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title TabGroup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TabGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverPanel: [0.82, 0.24]
    ListboxSelectedOption: [0.51, 0.24]
    MenuSubContent: [0.47, 0.10]
    RadioGroupItemTrigger: [0.40, 0.59]
    ListboxOptions: [0.33, 0.50]
    Field: [0.16, 0.68]
    MenuItem: [0.16, 0.50]
    MenuItems: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [PopoverPanel](headlessui-react-popoverpanel.md) |
| 0.22 | 1 | [ListboxSelectedOption](headlessui-react-listboxselectedoption.md) |
| 0.22 | 1 | [MenuSubContent](../radix-ui-primitives/radix-ui-react-menu-menusubcontent.md) |
| 0.23 | 1 | [RadioGroupItemTrigger](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitemtrigger.md) |
| 0.23 | 1 | [ListboxOptions](headlessui-react-listboxoptions.md) |
| 0.24 | 1 | [Field](headlessui-react-field.md) |
| 0.24 | 1 | [MenuItem](headlessui-react-menuitem.md) |
| 0.24 | 1 | [MenuItems](headlessui-react-menuitems.md) |
| 0.24 | 1 | [MenubarContent](../radix-ui-primitives/radix-ui-react-menubar-menubarcontent.md) |
| 0.24 | 1 | [MenuContent](../radix-ui-primitives/radix-ui-react-menu-menucontent.md) |
| 0.24 | 1 | [Fieldset](headlessui-react-fieldset.md) |
| 0.25 | 1 | [OneTimePasswordFieldInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) |
| 0.25 | 1 | [ToolbarToggleItem](../radix-ui-primitives/radix-ui-react-toolbar-toolbartoggleitem.md) |
| 0.25 | 2 | [HoverCardContent](../radix-ui-primitives/radix-ui-react-hover-card-hovercardcontent.md), [MenuRadioGroup](../radix-ui-primitives/radix-ui-react-menu-menuradiogroup.md) |
| 0.26 | 1 | [NzTreeVirtualScrollView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreevirtualscrollview.md) |
| 0.26 | 1 | [DialogPanel](headlessui-react-dialogpanel.md) |
| 0.26 | 1 | [TooltipContent](../radix-ui-primitives/radix-ui-react-tooltip-tooltipcontent.md) |
| 0.26 | 1 | [ToolbarLink](../radix-ui-primitives/radix-ui-react-toolbar-toolbarlink.md) |
| 0.26 | 1 | [HoverCardTrigger](../radix-ui-primitives/radix-ui-react-hover-card-hovercardtrigger.md) |
| 0.26 | 1 | [CollapsibleContent](../radix-ui-primitives/radix-ui-react-collapsible-collapsiblecontent.md) |
| 0.26 | 1 | [DialogBackdrop](headlessui-react-dialogbackdrop.md) |
| 0.26 | 18 | [AlertDialogAction](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogaction.md), [AlertDialogCancel](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md), [AlertDialogDescription](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md), [AlertDialogOverlay](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogoverlay.md), [AlertDialogTitle](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogtitle.md), [AlertDialogTrigger](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) and 12 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 18. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-react/src/components/tabs/tabs.tsx`
- Read on 2026-12-02
- Fingerprint `5145993fa3a5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
