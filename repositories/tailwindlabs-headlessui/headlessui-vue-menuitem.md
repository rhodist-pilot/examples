---
component: tailwindlabs/headlessui#packages/@headlessui-vue/src/components/menu/menu.ts:MenuItem
name: MenuItem
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 1.7.22
score: 81.42
dimensions:
  accessibility: 0.8333
  api-design: 1
  code-quality: 0.8691
  composition: 0.625
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.9656
  resilience: 1
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - component-description
  - edge-case-coverage
  - input-documentation
  - semantic-elements
  - simple-functions
  - small-files
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - ant-design/x#es/sender/components/TextArea.js:TextArea
  - acme/design-system#feature-barrel-compound/src/Menu/MenuItem.tsx:MenuItem
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/scenarios/components/IconButtonScenarios.kt:IconButtonBellShakeScenario
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/listbox/listbox.ts:ListboxOptions
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/popover/popover.ts:PopoverButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 793fe56718ca
---

# MenuItem

[← all components](../../README.md) · 81.4 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title MenuItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MenuItem"]{0.833, 1.000, 1.000, 0.071, 0.800, 0.966, 0.869, 1.000, 1.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 · 1 could not be checked | 83% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 5 of 5 | 97% |
| Code Quality | 0.08 | 70% | 6 of 8 | 87% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, disabled, id. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Complexity | Code Quality | 40% | No function in the component is too complex to follow. | The most complex function scores 22 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 66% | The component is small enough to read in one sitting. | The component is 506 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
component  onFocus  ·  role="menuitem"  ·  aria-disabled="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **component** — Interactive, with no accessible name.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Dialog](playground-vue-dialog.md) | 52.8 |
| [MenuWithTransition](playground-vue-menuwithtransition.md) | 63.2 |
| [MultipleElements](playground-vue-playgrounds-vue-src-components-menu-multiple-elements-multipleelements.md) | 64.0 |
| [MenuWithTransitionAndPopper](playground-vue-menuwithtransitionandpopper.md) | 66.8 |
| [MenuWithPopper](playground-vue-menuwithpopper.md) | 66.8 |
| [MenuWithFloatingUi](playground-vue-menuwithfloatingui.md) | 67.6 |

## How it compares

```mermaid
quadrantChart
    title MenuItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MenuItem · headlessui/vue: [0.93, 0.50] radius: 8, color: #1a7f37
    TextArea: [0.82, 0.29]
    MenuItem · fixture/feature-barrel-compound: [0.59, 0.27]
    IconButtonBellShakeScenario: [0.52, 0.10]
    ListboxOptions: [0.50, 0.49]
    PopoverButton: [0.49, 0.41]
    DisclosureButton: [0.30, 0.59]
    PopoverPanel: [0.18, 0.41]
    Tab: [0.08, 0.53]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.31 | 1 | [MenuItem · @fixture/feature-barrel-compound](../acme-design-system/fixture-feature-barrel-compound-menuitem.md) |
| 0.32 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |
| 0.32 | 1 | [ListboxOptions](headlessui-vue-listboxoptions.md) |
| 0.32 | 1 | [PopoverButton](headlessui-vue-popoverbutton.md) |
| 0.32 | 1 | [DisclosureButton](headlessui-vue-disclosurebutton.md) |
| 0.33 | 1 | [PopoverPanel](headlessui-vue-popoverpanel.md) |
| 0.33 | 1 | [Tab](headlessui-vue-tab.md) |
| 0.33 | 1 | [ListboxOption](headlessui-vue-listboxoption.md) |
| 0.34 | 1 | [RadioGroupOption](headlessui-vue-radiogroupoption.md) |
| 0.34 | 1 | [ComponentItemWidthPreview](../leboncoin-spark-android/spark-catalog-componentitemwidthpreview.md) |
| 0.34 | 1 | [MenuItems](headlessui-vue-menuitems.md) |
| 0.34 | 1 | [ComboboxOptions](headlessui-vue-comboboxoptions.md) |
| 0.34 | 1 | [PopoverGroup](headlessui-vue-popovergroup.md) |
| 0.35 | 1 | [Input](../umijs-dumi/dumi-input.md) |
| 0.35 | 1 | [ComboboxOption](headlessui-vue-comboboxoption.md) |
| 0.35 | 1 | [MenuItem · @radix-ui/react-menu](../radix-ui-primitives/radix-ui-react-menu-menuitem.md) |
| 0.35 | 1 | [NMenuOption](../tusen-ai-naive-ui/naive-ui-nmenuoption.md) |
| 0.35 | 1 | [MenuButton](headlessui-vue-menubutton.md) |
| 0.35 | 1 | [SteppedSlider](../leboncoin-spark-ios/spark-steppedslider.md) |
| 0.35 | 1 | [ProgressTrackerAccessibilityUIControl](../leboncoin-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) |
| 0.35 | 1 | [ToastTrigger](../leboncoin-spark-web/spark-ui-components-toasttrigger.md) |
| 0.35 | 1 | [ComboboxButton](headlessui-vue-comboboxbutton.md) |
| 0.35 | 1 | [ListboxButton](headlessui-vue-listboxbutton.md) |
| 0.35 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.35 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.35 | 1 | [TextFieldUIView](../leboncoin-spark-ios/spark-textfielduiview.md) |
| 0.36 | 1 | [Label](headlessui-vue-label.md) |
| 0.36 | 1 | [SparkUIProgressBarIndeterminate](../leboncoin-spark-ios/spark-sparkuiprogressbarindeterminate.md) |
| 0.36 | 1 | [PopoverOverlay](headlessui-vue-popoveroverlay.md) |
| 0.36 | 1 | [ButtonStaticScenario](../leboncoin-spark-android/spark-catalog-buttonstaticscenario.md) |
| 0.36 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.36 | 2 | [Description](headlessui-vue-description.md), [DisclosurePanel](headlessui-vue-disclosurepanel.md) |
| 0.36 | 1 | [NIcon](../tusen-ai-naive-ui/naive-ui-nicon.md) |
| 0.36 | 1 | [DialogBackdrop](headlessui-vue-dialogbackdrop.md) |
| 0.36 | 1 | [Hidden](headlessui-vue-hidden.md) |
| 0.36 | 1 | [DialogOverlay](headlessui-vue-dialogoverlay.md) |
| 0.36 | 1 | [SparkUIProgressBar](../leboncoin-spark-ios/spark-sparkuiprogressbar.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-vue/src/components/menu/menu.ts`
- Read on 2026-12-02
- Fingerprint `793fe56718ca`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
