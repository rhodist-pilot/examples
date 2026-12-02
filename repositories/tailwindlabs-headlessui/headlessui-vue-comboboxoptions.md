---
component: tailwindlabs/headlessui#packages/@headlessui-vue/src/components/combobox/combobox.ts:ComboboxOptions
name: ComboboxOptions
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 1.7.22
score: 77.29
dimensions:
  accessibility: 0.7619
  api-design: 1
  code-quality: 0.5333
  composition: 0.5
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - component-description
  - edge-case-coverage
  - few-todos
  - focus-management
  - form-integration
  - input-documentation
  - semantic-elements
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/listbox/listbox.ts:ListboxOptions
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/popover/popover.ts:PopoverOverlay
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/dialog/dialog.ts:DialogOverlay
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/combobox/combobox.ts:ComboboxLabel
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/listbox/listbox.ts:ListboxLabel
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: dc006bb6ccab
---

# ComboboxOptions

[← all components](../../README.md) · 77.3 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ComboboxOptions
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ComboboxOptions"]{0.762, 1.000, 1.000, 0.071, 0.831, 1.000, 0.533, 1.000, 1.000, 0.500, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 7 · 1 could not be checked | 76%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 3 of 6 | 53%, below threshold |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 50% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Focus management | Accessibility | 0% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, static, unmount, hold. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 77 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1245 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |
| Deferred work | Code Quality | 40% | The component's source records little deferred work in comments. | Resolve or file issues for the 3 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 44% | Raw bundle is 65237 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
component  aria-labelledby="(dynamic)"  ·  role="listbox"  ·  aria-multiselectable="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **component** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [VirtualExample](playground-vue-virtualexample.md) | 49.0 |
| [CommandPalette](playground-vue-commandpalette.md) | 53.5 |
| [CommandPaletteWithGroups](playground-vue-commandpalettewithgroups.md) | 53.8 |
| [ComboboxCountries](playground-vue-comboboxcountries.md) | 54.0 |
| [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md) | 54.0 |
| [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) | 54.0 |
| [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md) | 56.8 |
| [Form](playground-vue-form.md) | 60.0 |
| [MultiSelect](playground-vue-playgrounds-vue-src-components-combobox-multi-select-multiselect.md) | 60.2 |

## How it compares

```mermaid
quadrantChart
    title ComboboxOptions
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ComboboxOptions: [0.93, 0.50] radius: 8, color: #1a7f37
    ListboxOptions: [0.82, 0.68]
    PopoverOverlay: [0.13, 0.75]
    DialogOverlay: [0.11, 0.90]
    ComboboxLabel +1 tied: [0.10, 0.68]
    SwitchGroup: [0.09, 0.79]
    DialogPanel: [0.09, 0.77]
    TabPanel: [0.08, 0.89]
    DisclosurePanel: [0.08, 0.74]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.13 | 1 | [ListboxOptions](headlessui-vue-listboxoptions.md) |
| 0.33 | 1 | [PopoverOverlay](headlessui-vue-popoveroverlay.md) |
| 0.33 | 1 | [DialogOverlay](headlessui-vue-dialogoverlay.md) |
| 0.34 | 2 | [ComboboxLabel](headlessui-vue-comboboxlabel.md), [ListboxLabel](headlessui-vue-listboxlabel.md) |
| 0.34 | 1 | [SwitchGroup](headlessui-vue-switchgroup.md) |
| 0.34 | 1 | [DialogPanel](headlessui-vue-dialogpanel.md) |
| 0.34 | 1 | [TabPanel](headlessui-vue-tabpanel.md) |
| 0.34 | 1 | [DisclosurePanel](headlessui-vue-disclosurepanel.md) |
| 0.34 | 1 | [MenuItem](headlessui-vue-menuitem.md) |
| 0.34 | 1 | [ListboxOption](headlessui-vue-listboxoption.md) |
| 0.34 | 1 | [DialogTitle](headlessui-vue-dialogtitle.md) |
| 0.35 | 1 | [ForcePortalRoot](headlessui-vue-forceportalroot.md) |
| 0.35 | 1 | [MenuItems](headlessui-vue-menuitems.md) |
| 0.35 | 1 | [Hidden](headlessui-vue-hidden.md) |
| 0.35 | 1 | [RadioGroupOption](headlessui-vue-radiogroupoption.md) |
| 0.35 | 1 | [Label](headlessui-vue-label.md) |
| 0.35 | 1 | [ComboboxOption](headlessui-vue-comboboxoption.md) |
| 0.35 | 1 | [NzSplitterPanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsplitterpanel.md) |
| 0.35 | 1 | [RouterLink · vue-router](../vuejs-router/vue-router-routerlink.md) |
| 0.35 | 1 | [RouterLink · vue-router](../vuejs-router/vue-router-routerlink.md) |
| 0.35 | 1 | [TabList](headlessui-vue-tablist.md) |
| 0.35 | 1 | [CarouselItem](../tusen-ai-naive-ui/naive-ui-carouselitem.md) |
| 0.36 | 1 | [PortalGroup](headlessui-vue-portalgroup.md) |
| 0.36 | 1 | [NzDescriptionsItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdescriptionsitem.md) |
| 0.36 | 2 | [Portal](headlessui-vue-portal.md), [TabPanels](headlessui-vue-tabpanels.md) |
| 0.36 | 1 | [NzOptionGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzoptiongroup.md) |
| 0.36 | 1 | [Description](headlessui-vue-description.md) |
| 0.36 | 1 | [MenuButton](headlessui-vue-menubutton.md) |
| 0.37 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.37 | 1 | [DialogBackdrop](headlessui-vue-dialogbackdrop.md) |
| 0.37 | 1 | [ToastTrigger](../leboncoin-spark-web/spark-ui-components-toasttrigger.md) |
| 0.37 | 1 | [Input.Password](../ant-design-ant-design/antd-input-password.md) |
| 0.37 | 1 | [PopoverPanel](headlessui-vue-popoverpanel.md) |
| 0.37 | 1 | [ComboboxButton](headlessui-vue-comboboxbutton.md) |
| 0.37 | 1 | [PopoverGroup](headlessui-vue-popovergroup.md) |
| 0.37 | 2 | [DialogTrigger](../radix-ui-primitives/radix-ui-react-dialog-dialogtrigger.md), [PopoverTrigger](../radix-ui-primitives/radix-ui-react-popover-popovertrigger.md) |
| 0.37 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-vue/src/components/combobox/combobox.ts`
- Read on 2026-12-02
- Fingerprint `dc006bb6ccab`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
