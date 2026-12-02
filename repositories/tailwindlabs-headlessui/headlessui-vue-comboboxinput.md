---
component: tailwindlabs/headlessui#packages/@headlessui-vue/src/components/combobox/combobox.ts:ComboboxInput
name: ComboboxInput
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 1.7.22
score: 76.41
dimensions:
  accessibility: 0.8148
  api-design: 0.8809
  code-quality: 0.6737
  composition: 0.5
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.8344
  resilience: 0.8571
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-todos
  - focus-management
  - form-integration
  - input-documentation
  - semantic-elements
  - simple-functions
  - small-bundle
  - small-files
  - ssr-compatibility
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/radio-group/radio-group.ts:RadioGroupOption
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/listbox/listbox.ts:ListboxOption
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/listbox/listbox.ts:ListboxOptions
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/combobox/combobox.ts:ComboboxOption
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/listbox/listbox.ts:ListboxButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5c21525fb1bc
---

# ComboboxInput

[← all components](../../README.md) · 76.4 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ComboboxInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ComboboxInput"]{0.815, 1.000, 0.881, 0.071, 0.831, 0.834, 0.674, 1.000, 0.857, 0.500, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 9 · 1 could not be checked | 81% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 7 | 88% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 4 of 5 | 83% |
| Code Quality | 0.08 | 70% | 5 of 8 | 67%, below threshold |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 86% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, static, unmount, displayValue, defaultValue, id, onChange. |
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
| Bundle size | Performance | 44% | The component's built code stays within the organization's budget for its category. | Raw bundle is 65237 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/@headlessui-vue/src/components/combobox/combobox.ts:1286` | `no-unused-vars` | error | Variable 'displayValue' is declared but never used. Unused variables should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
component  onKeydown onFocus onBlur  ·  aria-controls="(dynamic)"  ·  aria-expanded="(dynamic)"  ·  aria-activedescendant="(dynamic)"  ·  aria-labelledby="(dynamic)"  ·  aria-autocomplete="list"  ·  role="combobox"
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [VirtualExample](playground-vue-virtualexample.md) | 53.1 |
| [CommandPalette](playground-vue-commandpalette.md) | 57.5 |
| [CommandPaletteWithGroups](playground-vue-commandpalettewithgroups.md) | 57.8 |
| [ComboboxCountries](playground-vue-comboboxcountries.md) | 58.0 |
| [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md) | 58.0 |
| [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) | 58.0 |
| [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md) | 61.1 |
| [Form](playground-vue-form.md) | 64.0 |
| [MultiSelect](playground-vue-playgrounds-vue-src-components-combobox-multi-select-multiselect.md) | 64.7 |

## How it compares

```mermaid
quadrantChart
    title ComboboxInput
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ComboboxInput: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioGroupOption: [0.82, 0.65]
    ListboxOption: [0.81, 0.59]
    ListboxOptions: [0.51, 0.71]
    ComboboxOption: [0.42, 0.45]
    ListboxButton: [0.35, 0.79]
    ComboboxButton: [0.35, 0.69]
    DisclosureButton: [0.10, 0.90]
    MenuItem: [0.08, 0.72]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [RadioGroupOption](headlessui-vue-radiogroupoption.md) |
| 0.36 | 1 | [ListboxOption](headlessui-vue-listboxoption.md) |
| 0.38 | 1 | [ListboxOptions](headlessui-vue-listboxoptions.md) |
| 0.38 | 1 | [ComboboxOption](headlessui-vue-comboboxoption.md) |
| 0.39 | 1 | [ListboxButton](headlessui-vue-listboxbutton.md) |
| 0.39 | 1 | [ComboboxButton](headlessui-vue-comboboxbutton.md) |
| 0.40 | 1 | [DisclosureButton](headlessui-vue-disclosurebutton.md) |
| 0.40 | 1 | [MenuItem](headlessui-vue-menuitem.md) |
| 0.41 | 1 | [ComboboxOptions](headlessui-vue-comboboxoptions.md) |
| 0.42 | 1 | [MenuButton](headlessui-vue-menubutton.md) |
| 0.43 | 1 | [TabGroup](headlessui-vue-tabgroup.md) |
| 0.43 | 1 | [Switch](headlessui-vue-switch.md) |
| 0.43 | 1 | [Tab · spark](../leboncoin-spark-android/spark-tab.md) |
| 0.43 | 1 | [Tab · @headlessui/vue](headlessui-vue-tab.md) |
| 0.44 | 1 | [ColorClear](../ant-design-ant-design/antd-colorclear.md) |
| 0.44 | 1 | [MenuItems](headlessui-vue-menuitems.md) |
| 0.44 | 1 | [NavigationRailItem](../leboncoin-spark-android/spark-navigationrailitem.md) |
| 0.45 | 2 | [RadioButton](../leboncoin-spark-android/spark-radiobutton.md), [Standalone · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.45 | 1 | [RadioGroup](headlessui-vue-radiogroup.md) |
| 0.46 | 1 | [RouterLink · vue-router](../vuejs-router/vue-router-routerlink.md) |
| 0.46 | 1 | [DialogOverlay](headlessui-vue-dialogoverlay.md) |
| 0.46 | 1 | [RouterLink · vue-router](../vuejs-router/vue-router-routerlink.md) |
| 0.46 | 1 | [Transfer.Search](../ant-design-ant-design/antd-transfer-search.md) |
| 0.46 | 2 | [Checkbox](../leboncoin-spark-android/spark-checkbox.md), [Standalone · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.46 | 2 | [ComboboxLabel](headlessui-vue-comboboxlabel.md), [ListboxLabel](headlessui-vue-listboxlabel.md) |
| 0.46 | 1 | [Dialog](headlessui-vue-dialog.md) |
| 0.46 | 1 | [ConfiguredChip](../leboncoin-spark-android/spark-catalog-configuredchip.md) |
| 0.46 | 1 | [DialogPanel](headlessui-vue-dialogpanel.md) |
| 0.46 | 1 | [PopoverPanel](headlessui-vue-popoverpanel.md) |
| 0.46 | 1 | [IconButton](../leboncoin-spark-android/spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.47 | 1 | [SparkNavigationRailItem](../leboncoin-spark-android/spark-sparknavigationrailitem.md) |
| 0.47 | 1 | [TabPanel](headlessui-vue-tabpanel.md) |
| 0.47 | 1 | [PopoverButton](headlessui-vue-popoverbutton.md) |
| 0.47 | 1 | [DialogTitle](headlessui-vue-dialogtitle.md) |
| 0.47 | 1 | [ButtonToggle](../leboncoin-spark-android/spark-catalog-buttontoggle.md) |
| 0.47 | 1 | [ConfiguredRadioButton](../leboncoin-spark-android/spark-catalog-configuredradiobutton.md) |
| 0.47 | 1 | [DisclosurePanel](headlessui-vue-disclosurepanel.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-vue/src/components/combobox/combobox.ts`
- Read on 2026-12-02
- Fingerprint `5c21525fb1bc`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
