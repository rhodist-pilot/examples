---
component: tailwindlabs/headlessui#packages/@headlessui-vue/src/components/radio-group/radio-group.ts:RadioGroupOption
name: RadioGroupOption
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 1.7.22
score: 79.76
dimensions:
  accessibility: 0.8636
  api-design: 0.7917
  code-quality: 0.8593
  composition: 0.8
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 1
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
  - form-integration
  - input-documentation
  - semantic-elements
  - simple-functions
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/listbox/listbox.ts:ListboxOption
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/combobox/combobox.ts:ComboboxOption
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/listbox/listbox.ts:ListboxOptions
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/menu/menu.ts:MenuItem
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/combobox/combobox.ts:ComboboxOptions
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e45964086f30
---

# RadioGroupOption

[← all components](../../README.md) · 79.8 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title RadioGroupOption
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RadioGroupOption"]{0.864, 1.000, 0.792, 0.071, 0.831, 1.000, 0.859, 1.000, 0.750, 0.800, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 7 · 1 could not be checked | 86% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 79% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 5 of 5 | 100% |
| Code Quality | 0.08 | 70% | 7 of 8 | 86% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 75% |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, value, disabled, id. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Complexity | Code Quality | 20% | No function in the component is too complex to follow. | The most complex function scores 26 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
component  onFocus onBlur  ·  role="radio"  ·  aria-checked="(dynamic)"  ·  aria-labelledby="(dynamic)"  ·  aria-describedby="(dynamic)"  ·  aria-disabled="(dynamic)"
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Form](playground-vue-form.md) | 64.0 |
| [RadioGroup](playground-vue-radiogroup.md) | 65.9 |

## How it compares

```mermaid
quadrantChart
    title RadioGroupOption
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RadioGroupOption: [0.93, 0.50] radius: 8, color: #1a7f37
    ListboxOption: [0.82, 0.38]
    ComboboxOption: [0.66, 0.10]
    ListboxOptions: [0.54, 0.62]
    MenuItem · headlessui/vue: [0.32, 0.65]
    ComboboxOptions: [0.20, 0.33]
    ListboxButton: [0.17, 0.79]
    ComboboxButton: [0.17, 0.58]
    ComboboxInput: [0.08, 0.20]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [ListboxOption](headlessui-vue-listboxoption.md) |
| 0.30 | 1 | [ComboboxOption](headlessui-vue-comboboxoption.md) |
| 0.31 | 1 | [ListboxOptions](headlessui-vue-listboxoptions.md) |
| 0.34 | 1 | [MenuItem · @headlessui/vue](headlessui-vue-menuitem.md) |
| 0.35 | 1 | [ComboboxOptions](headlessui-vue-comboboxoptions.md) |
| 0.35 | 1 | [ListboxButton](headlessui-vue-listboxbutton.md) |
| 0.35 | 1 | [ComboboxButton](headlessui-vue-comboboxbutton.md) |
| 0.36 | 1 | [ComboboxInput](headlessui-vue-comboboxinput.md) |
| 0.37 | 1 | [RadioTrigger](../radix-ui-primitives/radix-ui-react-radio-group-radiotrigger.md) |
| 0.37 | 1 | [DisclosureButton](headlessui-vue-disclosurebutton.md) |
| 0.37 | 1 | [Tab](headlessui-vue-tab.md) |
| 0.38 | 1 | [MenuItems](headlessui-vue-menuitems.md) |
| 0.39 | 1 | [SegmentedControl.Item](../leboncoin-spark-web/spark-ui-components-segmentedcontrol-item.md) |
| 0.39 | 1 | [MenuButton](headlessui-vue-menubutton.md) |
| 0.39 | 1 | [SparkRadioButton](../leboncoin-spark-android/spark-sparkradiobutton.md) |
| 0.40 | 1 | [DialogOverlay](headlessui-vue-dialogoverlay.md) |
| 0.40 | 2 | [ComboboxLabel](headlessui-vue-comboboxlabel.md), [ListboxLabel](headlessui-vue-listboxlabel.md) |
| 0.40 | 1 | [DialogPanel](headlessui-vue-dialogpanel.md) |
| 0.40 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.41 | 1 | [RadioButton](../tusen-ai-naive-ui/naive-ui-radiobutton.md) |
| 0.41 | 1 | [DialogTitle](headlessui-vue-dialogtitle.md) |
| 0.41 | 1 | [MenuItem · @radix-ui/react-menu](../radix-ui-primitives/radix-ui-react-menu-menuitem.md) |
| 0.41 | 1 | [SwitchGroup](headlessui-vue-switchgroup.md) |
| 0.41 | 1 | [PopoverButton](headlessui-vue-popoverbutton.md) |
| 0.41 | 1 | [PopoverOverlay](headlessui-vue-popoveroverlay.md) |
| 0.41 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |
| 0.41 | 1 | [Hidden](headlessui-vue-hidden.md) |
| 0.42 | 1 | [NzSegmentedItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsegmenteditem.md) |
| 0.42 | 1 | [TabList](headlessui-vue-tablist.md) |
| 0.42 | 1 | [ConfiguredRadioButton](../leboncoin-spark-android/spark-catalog-configuredradiobutton.md) |
| 0.42 | 1 | [RouterLink](../vuejs-router/vue-router-routerlink.md) |
| 0.42 | 1 | [Label](headlessui-vue-label.md) |
| 0.42 | 1 | [CarouselItem](../tusen-ai-naive-ui/naive-ui-carouselitem.md) |
| 0.42 | 1 | [TabPanel](headlessui-vue-tabpanel.md) |
| 0.42 | 1 | [DisclosurePanel](headlessui-vue-disclosurepanel.md) |
| 0.42 | 1 | [Description](headlessui-vue-description.md) |
| 0.42 | 1 | [PopoverPanel](headlessui-vue-popoverpanel.md) |
| 0.42 | 1 | [SwitchLabelled](../leboncoin-spark-android/spark-switchlabelled.md) |
| 0.42 | 1 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-vue/src/components/radio-group/radio-group.ts`
- Read on 2026-12-02
- Fingerprint `e45964086f30`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
