---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/hidden-input.svelte:HiddenInput
name: HiddenInput
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 68.44
dimensions:
  accessibility: 1
  api-design: 0.25
  code-quality: 0.9375
  composition: 0.6
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.905
  resilience: 0
  security: 1
  testing: 0.5385
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - form-integration
  - import-hygiene
  - input-defaults
  - input-documentation
  - interaction-tests
  - null-tolerance
  - state-coverage
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#playgrounds/react/components/input.tsx:Input
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/command/components/command-input.svelte:CommandInput
  - umijs/dumi#theme-default/slots/SearchBar/Input.js:Input
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/View/UIKit/TextFieldUIView.swift:TextFieldUIView
  - ant-design/ant-design#components/steps/index.tsx:Steps
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3366ef491427
---

# HiddenInput

[← all components](../../README.md) · 68.4 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title HiddenInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["HiddenInput"]{1.000, 1.000, 0.250, 0.071, 0.538, 0.905, 0.938, 1.000, 0.000, 0.600, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 5 | 25%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 91% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: value. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 1 deep: 2 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
input  when mergedProps.type is 'checkbox'
input  when mergedProps.type is not 'checkbox'
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SelectHiddenInput](bits-ui-selecthiddeninput.md) | 55.5 |
| [CheckboxInput](bits-ui-checkboxinput.md) | 63.2 |
| [DateFieldHiddenInput](bits-ui-datefieldhiddeninput.md) | 63.2 |
| [RadioGroupInput](bits-ui-radiogroupinput.md) | 63.2 |
| [RatingGroupInput](bits-ui-ratinggroupinput.md) | 63.2 |
| [SwitchInput](bits-ui-switchinput.md) | 63.2 |
| [TimeFieldHiddenInput](bits-ui-timefieldhiddeninput.md) | 63.2 |

## How it compares

```mermaid
quadrantChart
    title HiddenInput
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    HiddenInput: [0.93, 0.50] radius: 8, color: #1a7f37
    Input · playground-react: [0.82, 0.19]
    CommandInput: [0.48, 0.44]
    Input · dumi: [0.42, 0.52]
    TextFieldUIView: [0.19, 0.66]
    Steps: [0.15, 0.41]
    IconButtonBellShakeScenario: [0.12, 0.29]
    PickerButton: [0.09, 0.55]
    PanelPresets: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [Input · playground-react](../tailwindlabs-headlessui/playground-react-input.md) |
| 0.25 | 1 | [CommandInput](bits-ui-commandinput.md) |
| 0.26 | 1 | [Input · dumi](../umijs-dumi/dumi-input.md) |
| 0.28 | 1 | [TextFieldUIView](../leboncoin-spark-ios/spark-textfielduiview.md) |
| 0.29 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.29 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |
| 0.30 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.30 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.30 | 1 | [TextEditorUIView](../leboncoin-spark-ios/spark-texteditoruiview.md) |
| 0.31 | 1 | [CollapsibleReplacementTest](../sveltejs-kit/tests-collapsiblereplacementtest.md) |
| 0.31 | 1 | [SelectHiddenInput](bits-ui-selecthiddeninput.md) |
| 0.31 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.31 | 1 | [CopyCodeButton](docs-copycodebutton.md) |
| 0.31 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.31 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.32 | 1 | [ScrollAreaScrollbarVisible](bits-ui-scrollareascrollbarvisible.md) |
| 0.32 | 1 | [PreviewSwitch](docs-previewswitch.md) |
| 0.32 | 1 | [PopperContent](bits-ui-poppercontent.md) |
| 0.32 | 1 | [ComboboxInput](bits-ui-comboboxinput.md) |
| 0.32 | 3 | [TextFieldMandatoryWithHelper](../leboncoin-spark-android/spark-catalog-textfieldmandatorywithhelper.md), [TextFieldWithCounter](../leboncoin-spark-android/spark-catalog-textfieldwithcounter.md), [TextFieldWithState](../leboncoin-spark-android/spark-catalog-textfieldwithstate.md) |
| 0.32 | 1 | [TextFieldWithIcon](../leboncoin-spark-android/spark-catalog-textfieldwithicon.md) |
| 0.32 | 1 | [A](docs-a.md) |
| 0.32 | 1 | [ComponentItemWidthPreview](../leboncoin-spark-android/spark-catalog-componentitemwidthpreview.md) |
| 0.32 | 1 | [MobileLink](docs-mobilelink.md) |
| 0.33 | 1 | [TextFieldWithPrefixSuffixButton](../leboncoin-spark-android/spark-catalog-textfieldwithprefixsuffixbutton.md) |
| 0.33 | 1 | [LabelTest](../sveltejs-kit/tests-labeltest.md) |
| 0.33 | 1 | [Button · docs](docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.33 | 1 | [ChipInput](../leboncoin-spark-android/spark-catalog-chipinput.md) |
| 0.33 | 1 | [CloseButton](../tailwindlabs-headlessui/headlessui-react-closebutton.md) |
| 0.33 | 1 | [TextFieldWithIconButton](../leboncoin-spark-android/spark-catalog-textfieldwithiconbutton.md) |
| 0.33 | 6 | [CheckboxInput](bits-ui-checkboxinput.md), [DateFieldHiddenInput](bits-ui-datefieldhiddeninput.md), [RadioGroupInput](bits-ui-radiogroupinput.md), [RatingGroupInput](bits-ui-ratinggroupinput.md), [SwitchInput](bits-ui-switchinput.md), [TimeFieldHiddenInput](bits-ui-timefieldhiddeninput.md) |
| 0.33 | 1 | [NormalCancelBtn](../ant-design-ant-design/antd-normalcancelbtn.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/utilities/hidden-input.svelte`
- Read on 2026-12-02
- Fingerprint `3366ef491427`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
