---
component: tailwindlabs/headlessui#packages/@headlessui-vue/src/components/combobox/combobox.ts:Combobox
name: Combobox
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 1.7.22
score: 73.42
dimensions:
  accessibility: null
  api-design: 0.8898
  code-quality: 0.5333
  composition: 0.25
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 1
  resilience: 0.8333
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - component-description
  - edge-case-coverage
  - few-todos
  - input-documentation
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/listbox/listbox.ts:Listbox
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/radio-group/radio-group.ts:RadioGroup
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/dialog/dialog.ts:Dialog
  - leboncoin/spark-web#packages/components/src/drawer/Drawer.tsx:Drawer
  - leboncoin/spark-web#packages/components/src/dialog/Dialog.tsx:Dialog
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 2ba910510ac4
---

# Combobox

[← all components](../../README.md) · 73.4 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Combobox
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Combobox"]{1.000, 0.890, 0.071, 0.831, 1.000, 0.533, 1.000, 0.833, 0.250, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 7 of 7 | 89% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 3 of 6 | 53%, below threshold |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 83% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 25%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, disabled, by, modelValue, defaultValue, form, name, nullable, multiple, immediate, virtual, onUpdate:modelValue. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 77 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1245 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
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

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
component
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **component** — Rhodist could not tell what kind of element \<component> is.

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
    title Combobox
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Combobox: [0.93, 0.50] radius: 8, color: #1a7f37
    Listbox: [0.82, 0.66]
    RadioGroup · headlessui/vue: [0.50, 0.74]
    Dialog · headlessui/vue: [0.22, 0.48]
    Drawer: [0.13, 0.64]
    Dialog · spark-ui/components: [0.12, 0.55]
    TabGroup: [0.10, 0.74]
    PopoverPanel: [0.09, 0.69]
    DialogBackdrop: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.03 | 1 | [Listbox](headlessui-vue-listbox.md) |
| 0.20 | 1 | [RadioGroup · @headlessui/vue](headlessui-vue-radiogroup.md) |
| 0.35 | 1 | [Dialog · @headlessui/vue](headlessui-vue-dialog.md) |
| 0.39 | 1 | [Drawer](../leboncoin-spark-web/spark-ui-components-drawer.md) |
| 0.40 | 1 | [Dialog · @spark-ui/components](../leboncoin-spark-web/spark-ui-components-dialog.md) |
| 0.41 | 1 | [TabGroup](headlessui-vue-tabgroup.md) |
| 0.41 | 1 | [PopoverPanel](headlessui-vue-popoverpanel.md) |
| 0.42 | 1 | [DialogBackdrop](headlessui-vue-dialogbackdrop.md) |
| 0.42 | 1 | [TabPanel](headlessui-vue-tabpanel.md) |
| 0.42 | 1 | [AlertDialog](../leboncoin-spark-web/spark-ui-components-alertdialog.md) |
| 0.42 | 1 | [Disclosure · @headlessui/vue](headlessui-vue-disclosure.md) |
| 0.43 | 1 | [Switch](headlessui-vue-switch.md) |
| 0.43 | 1 | [DialogOverlay](headlessui-vue-dialogoverlay.md) |
| 0.43 | 2 | [ComboboxLabel](headlessui-vue-comboboxlabel.md), [ListboxLabel](headlessui-vue-listboxlabel.md) |
| 0.43 | 1 | [PopoverButton](headlessui-vue-popoverbutton.md) |
| 0.43 | 1 | [DialogPanel](headlessui-vue-dialogpanel.md) |
| 0.43 | 1 | [PopoverOverlay](headlessui-vue-popoveroverlay.md) |
| 0.44 | 1 | [Popover](headlessui-vue-popover.md) |
| 0.44 | 1 | [Nudger](../leboncoin-spark-android/spark-nudger.md) |
| 0.44 | 1 | [ToggleGroup](../leboncoin-spark-web/spark-ui-components-togglegroup.md) |
| 0.45 | 1 | [NzCollapse](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapse.md) |
| 0.45 | 1 | [Input](../leboncoin-spark-android/spark-input.md) |
| 0.45 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.45 | 1 | [Tree](../ant-design-ant-design/antd-tree.md) |
| 0.45 | 1 | [PopoverGroup](headlessui-vue-popovergroup.md) |
| 0.45 | 5 | [IconToggleButtonContrast](../leboncoin-spark-android/spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](../leboncoin-spark-android/spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](../leboncoin-spark-android/spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](../leboncoin-spark-android/spark-icontogglebuttonoutlined.md), [IconToggleButtonTinted](../leboncoin-spark-android/spark-icontogglebuttontinted.md) |
| 0.45 | 1 | [NzOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzoption.md) |
| 0.45 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.45 | 1 | [Skeleton](../tusen-ai-naive-ui/naive-ui-skeleton.md) |
| 0.45 | 1 | [DisclosureButton](headlessui-vue-disclosurebutton.md) |
| 0.45 | 1 | [TransitionRoot](headlessui-vue-transitionroot.md) |
| 0.46 | 1 | [ConfigProvider](../ant-design-ant-design/antd-configprovider.md) |
| 0.46 | 1 | [NzSubmenuInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.46 | 1 | [Disclosure · @headlessui/react](headlessui-react-disclosure.md) |
| 0.46 | 1 | [RadioGroup · @headlessui/react](headlessui-react-radiogroup.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-vue/src/components/combobox/combobox.ts`
- Read on 2026-12-02
- Fingerprint `2ba910510ac4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
