---
component: tailwindlabs/headlessui#packages/@headlessui-react/src/components/combobox/combobox.tsx:ComboboxOptions
name: ComboboxOptions
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 2.2.10
score: 73.51
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.5333
  composition: 0.375
  dependencies: 1
  documentation: 0.0714
  i18n: 1
  performance: 0.8572
  resilience: 1
  security: 1
  testing: 0.78
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-todos
  - input-documentation
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/slider/src/slider.tsx:SliderBubbleInput
  - radix-ui/primitives#packages/react/tabs/src/tabs.tsx:TabsContent
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/listbox/listbox.tsx:ListboxOptions
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/menu/menu.tsx:MenuItems
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/menu/menu.tsx:MenuItem
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 11dff63398a5
---

# ComboboxOptions

[← all components](../../README.md) · 73.5 · react · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ComboboxOptions
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ComboboxOptions"]{1.000, 0.600, 0.071, 0.780, 0.857, 0.533, 1.000, 1.000, 1.000, 0.375, 1.000}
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
| Testing | 0.12 | 60% | 2 of 4 | 78% |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 3 of 6 | 53%, below threshold |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, hold, anchor, portal, modal, transition. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 69 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1263 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: id, hold, anchor, portal, modal, transition. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |
| Deferred work | Code Quality | 40% | The component's source records little deferred work in comments. | Resolve or file issues for the 3 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 144394 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 20381 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Dependency weight | Performance | 23% | The component delivers 334.4 KB of code from outside its repository, most of it from @floating-ui/react, @react-aria/interactions, @floating-ui/core. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Lint violations | Code Quality | 25% | Fix the 5 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

5 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/@headlessui-react/src/components/combobox/combobox.tsx:341` | `react/exhaustive-deps` | error | React Hook useCallback has missing dependencies: 'data.mode', and 'compare' |
| `packages/@headlessui-react/src/components/combobox/combobox.tsx:1348` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'data' |
| `packages/@headlessui-react/src/components/combobox/combobox.tsx:1360` | `react/exhaustive-deps` | error | React Hook useMemo has unnecessary dependency: data.virtual.options |
| `packages/@headlessui-react/src/components/combobox/combobox.tsx:1455` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'machine.selectors' |
| `packages/@headlessui-react/src/components/combobox/combobox.tsx:1482` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'machine.selectors' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Portal
└─ ComboboxDataContext.Provider  text from i18n
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ComboboxDataContext.Provider | — | _not audited_ |
| [Portal](headlessui-react-portal.md) | `../portal/portal` | 73.9 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ComboboxOptions
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ComboboxOptions: [0.93, 0.50] radius: 8, color: #1a7f37
    SliderBubbleInput: [0.82, 0.28]
    TabsContent: [0.82, 0.31]
    ListboxOptions: [0.76, 0.56]
    MenuItems: [0.67, 0.56]
    MenuItem: [0.34, 0.56]
    ScrollAreaThumb: [0.14, 0.10]
    Fieldset: [0.10, 0.65]
    ScrollAreaScrollbar: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.13 | 1 | [SliderBubbleInput](../radix-ui-primitives/radix-ui-react-slider-sliderbubbleinput.md) |
| 0.13 | 1 | [TabsContent](../radix-ui-primitives/radix-ui-react-tabs-tabscontent.md) |
| 0.13 | 1 | [ListboxOptions](headlessui-react-listboxoptions.md) |
| 0.13 | 1 | [MenuItems](headlessui-react-menuitems.md) |
| 0.15 | 1 | [MenuItem](headlessui-react-menuitem.md) |
| 0.16 | 1 | [ScrollAreaThumb](../radix-ui-primitives/radix-ui-react-scroll-area-scrollareathumb.md) |
| 0.17 | 1 | [Fieldset](headlessui-react-fieldset.md) |
| 0.17 | 1 | [ScrollAreaScrollbar](../radix-ui-primitives/radix-ui-react-scroll-area-scrollareascrollbar.md) |
| 0.17 | 1 | [DialogPanel](headlessui-react-dialogpanel.md) |
| 0.17 | 1 | [OneTimePasswordFieldInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) |
| 0.18 | 1 | [TabPanel](headlessui-react-tabpanel.md) |
| 0.18 | 1 | [ToolbarToggleItem](../radix-ui-primitives/radix-ui-react-toolbar-toolbartoggleitem.md) |
| 0.18 | 2 | [HoverCardContent](../radix-ui-primitives/radix-ui-react-hover-card-hovercardcontent.md), [MenuRadioGroup](../radix-ui-primitives/radix-ui-react-menu-menuradiogroup.md) |
| 0.18 | 1 | [CollapsibleContent](../radix-ui-primitives/radix-ui-react-collapsible-collapsiblecontent.md) |
| 0.18 | 1 | [Field](headlessui-react-field.md) |
| 0.18 | 1 | [DialogBackdrop](headlessui-react-dialogbackdrop.md) |
| 0.18 | 23 | [AlertDialogAction](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogaction.md), [AlertDialogCancel](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md), [AlertDialogDescription](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md), [AlertDialogOverlay](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogoverlay.md), [AlertDialogTitle](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogtitle.md), [AlertDialogTrigger](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) and 17 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 23. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-react/src/components/combobox/combobox.tsx`
- Read on 2026-12-02
- Fingerprint `11dff63398a5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
