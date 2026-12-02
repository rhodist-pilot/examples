---
component: tailwindlabs/headlessui#packages/@headlessui-vue/src/components/listbox/listbox.ts:ListboxOption
name: ListboxOption
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 1.7.22
score: 78.35
dimensions:
  accessibility: 0.8333
  api-design: 0.7083
  code-quality: 0.7677
  composition: 1
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.9416
  resilience: 0.75
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - input-documentation
  - semantic-elements
  - simple-functions
  - small-files
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/combobox/combobox.ts:ComboboxOption
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/radio-group/radio-group.ts:RadioGroupOption
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/listbox/listbox.ts:ListboxOptions
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/menu/menu.ts:MenuItem
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/tabs/tabs.ts:Tab
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 236f79dae8d1
---

# ListboxOption

[← all components](../../README.md) · 78.3 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ListboxOption
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ListboxOption"]{0.833, 1.000, 0.708, 0.071, 0.831, 0.942, 0.768, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 · 1 could not be checked | 83% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 71% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 5 of 5 | 94% |
| Code Quality | 0.08 | 70% | 6 of 8 | 77% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 75% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, value, disabled, id. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 36 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| File size | Code Quality | 29% | The component is small enough to read in one sitting. | The component is 724 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
component  onFocus  ·  role="option"  ·  aria-disabled="(dynamic)"  ·  aria-selected="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **component** — Interactive, with no accessible name.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Home](playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) | 51.1 |
| [Home](playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md) | 51.4 |
| [Listbox](playground-vue-listbox.md) | 62.3 |
| [MultipleElements](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) | 62.8 |
| [Form](playground-vue-form.md) | 64.0 |
| [MultiSelect](playground-vue-playgrounds-vue-src-components-listbox-multi-select-multiselect.md) | 64.1 |

## How it compares

```mermaid
quadrantChart
    title ListboxOption
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ListboxOption: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxOption: [0.82, 0.34]
    RadioGroupOption: [0.27, 0.57]
    ListboxOptions: [0.19, 0.64]
    MenuItem · headlessui/vue: [0.13, 0.66]
    Tab · headlessui/vue: [0.13, 0.73]
    CarouselItem: [0.12, 0.10]
    ComboboxOptions: [0.10, 0.48]
    ComboboxButton: [0.08, 0.62]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.10 | 1 | [ComboboxOption](headlessui-vue-comboboxoption.md) |
| 0.29 | 1 | [RadioGroupOption](headlessui-vue-radiogroupoption.md) |
| 0.31 | 1 | [ListboxOptions](headlessui-vue-listboxoptions.md) |
| 0.33 | 1 | [MenuItem · @headlessui/vue](headlessui-vue-menuitem.md) |
| 0.33 | 1 | [Tab · @headlessui/vue](headlessui-vue-tab.md) |
| 0.34 | 1 | [CarouselItem](../tusen-ai-naive-ui/naive-ui-carouselitem.md) |
| 0.34 | 1 | [ComboboxOptions](headlessui-vue-comboboxoptions.md) |
| 0.35 | 1 | [ComboboxButton](headlessui-vue-comboboxbutton.md) |
| 0.35 | 1 | [ListboxButton](headlessui-vue-listboxbutton.md) |
| 0.36 | 1 | [ComboboxInput](headlessui-vue-comboboxinput.md) |
| 0.37 | 1 | [DisclosureButton](headlessui-vue-disclosurebutton.md) |
| 0.38 | 1 | [MenuItems](headlessui-vue-menuitems.md) |
| 0.38 | 2 | [RadioButton](../leboncoin-spark-android/spark-radiobutton.md), [Standalone](../leboncoin-spark-android/spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.39 | 1 | [DialogOverlay](headlessui-vue-dialogoverlay.md) |
| 0.39 | 1 | [MenuButton](headlessui-vue-menubutton.md) |
| 0.39 | 2 | [ComboboxLabel](headlessui-vue-comboboxlabel.md), [ListboxLabel](headlessui-vue-listboxlabel.md) |
| 0.39 | 1 | [Tab · spark](../leboncoin-spark-android/spark-tab.md) |
| 0.39 | 1 | [DialogPanel](headlessui-vue-dialogpanel.md) |
| 0.39 | 1 | [NavigationRailItem](../leboncoin-spark-android/spark-navigationrailitem.md) |
| 0.40 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.40 | 1 | [DialogTitle](headlessui-vue-dialogtitle.md) |
| 0.40 | 1 | [SwitchGroup](headlessui-vue-switchgroup.md) |
| 0.40 | 1 | [MenuItem · @radix-ui/react-menu](../radix-ui-primitives/radix-ui-react-menu-menuitem.md) |
| 0.41 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |
| 0.41 | 1 | [PopoverOverlay](headlessui-vue-popoveroverlay.md) |
| 0.41 | 1 | [PopoverButton](headlessui-vue-popoverbutton.md) |
| 0.41 | 1 | [Hidden](headlessui-vue-hidden.md) |
| 0.41 | 1 | [Label](headlessui-vue-label.md) |
| 0.41 | 1 | [TabList](headlessui-vue-tablist.md) |
| 0.41 | 1 | [RouterLink](../vuejs-router/vue-router-routerlink.md) |
| 0.41 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.41 | 1 | [DisclosurePanel](headlessui-vue-disclosurepanel.md) |
| 0.41 | 1 | [TabPanel](headlessui-vue-tabpanel.md) |
| 0.41 | 1 | [Description](headlessui-vue-description.md) |
| 0.41 | 1 | [ConfiguredChip](../leboncoin-spark-android/spark-catalog-configuredchip.md) |
| 0.41 | 1 | [ForcePortalRoot](headlessui-vue-forceportalroot.md) |
| 0.41 | 1 | [ConfiguredRadioButton](../leboncoin-spark-android/spark-catalog-configuredradiobutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-vue/src/components/listbox/listbox.ts`
- Read on 2026-12-02
- Fingerprint `236f79dae8d1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
