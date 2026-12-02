---
component: tailwindlabs/headlessui#packages/@headlessui-react/src/components/popover/popover.tsx:PopoverPanel
name: PopoverPanel
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 2.2.10
score: 65.6
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.6047
  composition: 0.375
  dependencies: 1
  documentation: 0.0714
  i18n: 0
  performance: 0.3093
  resilience: 1
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: null
findings: 18
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-todos
  - input-documentation
  - light-dependencies
  - lint-compliance
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - small-files
  - ssr-compatibility
  - state-coverage
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/menu/src/menu.tsx:MenuSubContent
  - radix-ui/primitives#packages/react/radio-group/src/radio-group.tsx:RadioGroupItemTrigger
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/listbox/listbox.tsx:ListboxOptions
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/field/field.tsx:Field
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/disclosure/disclosure.tsx:DisclosurePanel
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a7de7f7471fb
---

# PopoverPanel

[← all components](../../README.md) · 65.6 · react · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PopoverPanel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PopoverPanel"]{1.000, 0.600, 0.071, 0.740, 0.309, 0.605, 1.000, 0.000, 1.000, 0.375, 1.000}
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
| Performance | 0.05 | 60% | 2 of 5 | 31%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 8 | 60%, below threshold |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 2 of 2 | 100% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, focus, anchor, portal, modal, transition. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 46 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 106096 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 925 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: id, focus, anchor, portal, modal, transition. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Compressed bundle size | Performance | 2% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 15111 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Dependency weight | Performance | 25% | The component delivers little code from outside its own repository. | The component delivers 304.2 KB of code from outside its repository, most of it from @floating-ui/react, @react-aria/interactions, @floating-ui/core. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Deferred work | Code Quality | 40% | The component's source records little deferred work in comments. | Resolve or file issues for the 3 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |
| Lint violations | Code Quality | 55% | The component's code meets the organization's lint rules. | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/@headlessui-react/src/components/popover/popover.tsx:321` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'machine.selectors' |
| `packages/@headlessui-react/src/components/popover/popover.tsx:391` | `no-unused-expressions` | error | Expected expression to be used |
| `packages/@headlessui-react/src/components/popover/popover.tsx:811` | `react/exhaustive-deps` | error | React Hook useEffect has an unnecessary dependency: internalPanelRef.current. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 5 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ResetOpenClosedProvider
└─ PopoverPanelContext.Provider
   └─ CloseProvider
      └─ Portal                  text from computed
         ├─ Hidden               when visible is true and isPortalled is true  ·  onFocus
         └─ Hidden               when visible is true and isPortalled is true  ·  onFocus
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [CloseProvider](headlessui-react-closeprovider.md) | `../../internal/close-provider` | 60.0 |
| [Hidden](headlessui-vue-hidden.md) | `../../internal/hidden` | 70.2 |
| PopoverPanelContext.Provider | — | _not audited_ |
| [Portal](headlessui-react-portal.md) | `../portal/portal` | 74.0 |
| [ResetOpenClosedProvider](headlessui-react-resetopenclosedprovider.md) | `../../internal/open-closed` | 68.8 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title PopoverPanel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PopoverPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuSubContent: [0.82, 0.38]
    RadioGroupItemTrigger: [0.54, 0.82]
    ListboxOptions: [0.52, 0.74]
    Field: [0.38, 0.90]
    DisclosurePanel: [0.27, 0.88]
    MenuContent: [0.22, 0.13]
    MenuItem: [0.15, 0.74]
    MenuItems: [0.08, 0.74]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [MenuSubContent](../radix-ui-primitives/radix-ui-react-menu-menusubcontent.md) |
| 0.17 | 1 | [RadioGroupItemTrigger](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitemtrigger.md) |
| 0.17 | 1 | [ListboxOptions](headlessui-react-listboxoptions.md) |
| 0.18 | 1 | [Field](headlessui-react-field.md) |
| 0.18 | 1 | [DisclosurePanel](headlessui-react-disclosurepanel.md) |
| 0.19 | 1 | [MenuContent](../radix-ui-primitives/radix-ui-react-menu-menucontent.md) |
| 0.19 | 1 | [MenuItem](headlessui-react-menuitem.md) |
| 0.19 | 1 | [MenuItems](headlessui-react-menuitems.md) |
| 0.19 | 1 | [TooltipContent](../radix-ui-primitives/radix-ui-react-tooltip-tooltipcontent.md) |
| 0.20 | 1 | [MenubarContent](../radix-ui-primitives/radix-ui-react-menubar-menubarcontent.md) |
| 0.20 | 1 | [DialogPanel](headlessui-react-dialogpanel.md) |
| 0.20 | 2 | [DialogContent](../radix-ui-primitives/radix-ui-react-dialog-dialogcontent.md), [PopoverContent](../radix-ui-primitives/radix-ui-react-popover-popovercontent.md) |
| 0.20 | 1 | [Fieldset](headlessui-react-fieldset.md) |
| 0.20 | 1 | [RovingFocusGroupItem](../radix-ui-primitives/radix-ui-react-roving-focus-rovingfocusgroupitem.md) |
| 0.20 | 1 | [Tooltip](headlessui-react-tooltip.md) |
| 0.20 | 1 | [DialogBackdrop](headlessui-react-dialogbackdrop.md) |
| 0.21 | 1 | [DialogOverlay](../radix-ui-primitives/radix-ui-react-dialog-dialogoverlay.md) |
| 0.21 | 1 | [OneTimePasswordFieldInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) |
| 0.21 | 1 | [TabGroup](headlessui-react-tabgroup.md) |
| 0.21 | 1 | [ToolbarToggleItem](../radix-ui-primitives/radix-ui-react-toolbar-toolbartoggleitem.md) |
| 0.21 | 1 | [NzTreeVirtualScrollView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreevirtualscrollview.md) |
| 0.21 | 2 | [HoverCardContent](../radix-ui-primitives/radix-ui-react-hover-card-hovercardcontent.md), [MenuRadioGroup](../radix-ui-primitives/radix-ui-react-menu-menuradiogroup.md) |
| 0.21 | 1 | [HoverCardTrigger](../radix-ui-primitives/radix-ui-react-hover-card-hovercardtrigger.md) |
| 0.21 | 1 | [ToolbarLink](../radix-ui-primitives/radix-ui-react-toolbar-toolbarlink.md) |
| 0.21 | 1 | [ComboboxOptions](headlessui-react-comboboxoptions.md) |
| 0.22 | 1 | [TooltipArrow](../radix-ui-primitives/radix-ui-react-tooltip-tooltiparrow.md) |
| 0.22 | 1 | [RadioGroupOption](headlessui-react-radiogroupoption.md) |
| 0.22 | 1 | [RovingFocusGroup](../radix-ui-primitives/radix-ui-react-roving-focus-rovingfocusgroup.md) |
| 0.22 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.22 | 2 | [PopoverAnchor](../radix-ui-primitives/radix-ui-react-popover-popoveranchor.md), [PopoverArrow](../radix-ui-primitives/radix-ui-react-popover-popoverarrow.md) |
| 0.22 | 1 | [TabPanel](headlessui-react-tabpanel.md) |
| 0.23 | 1 | [CollapsibleContent](../radix-ui-primitives/radix-ui-react-collapsible-collapsiblecontent.md) |
| 0.23 | 1 | [MenubarMenu](../radix-ui-primitives/radix-ui-react-menubar-menubarmenu.md) |
| 0.23 | 4 | [AlertDialogAction](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogaction.md), [AlertDialogCancel](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md), [AlertDialogDescription](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md), [AlertDialogOverlay](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogoverlay.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-react/src/components/popover/popover.tsx`
- Read on 2026-12-02
- Fingerprint `a7de7f7471fb`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
