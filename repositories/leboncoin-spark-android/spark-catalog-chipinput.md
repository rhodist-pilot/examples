---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/chips/ChipsExamples.kt:ChipInput
name: ChipInput
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: 5.1.0
score: 56.17
dimensions:
  accessibility: 0.5625
  api-design: 0.5
  code-quality: 0.9539
  composition: 0.3
  dependencies: 1
  documentation: 0.6667
  i18n: null
  performance: 0
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - error-containment
  - few-runtime-dependencies
  - form-field-name
  - form-integration
  - labels-from-page
  - loading-state-handling
  - style-overrides
  - test-existence
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/textfields/TextFieldsExampleSourceUrl.kt:TextFieldMandatoryWithHelper
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/textfields/TextFieldsExampleSourceUrl.kt:TextFieldWithCounter
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/textfields/TextFieldsExampleSourceUrl.kt:TextFieldWithState
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/scenarios/components/PlaceholderScenarios.kt:PlaceholderScenario
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/textfields/TextFieldsExampleSourceUrl.kt:TextFieldWithIcon
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: f3c86904be22
---

# ChipInput

[← all components](../../README.md) · 56.2 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title ChipInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ChipInput"]{0.563, 1.000, 0.500, 0.667, 0.000, 0.000, 0.954, 1.000, 0.000, 0.300, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 5 | 56%, below threshold |
| Design Token Compliance | 0.12 | 60% | 2 of 2 | 100% |
| API Design | 0.10 | 70% | 1 of 3 | 50%, below threshold |
| Documentation | 0.10 | 70% | 4 of 6 | 67%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 1 | 0%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 95% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 4 | 30%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there; in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).

## What it renders

2 elements, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
TextField  1 styles
FlowRow    1 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **TextField** — Interactive, with no accessible name.
- (!) **TextField** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ChipInput
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ChipInput: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldMandatoryWithHelper +2 tied: [0.82, 0.41]
    PlaceholderScenario: [0.78, 0.39]
    TextFieldWithIcon: [0.78, 0.41]
    TextFieldWithPrefixSuffixButton: [0.72, 0.41]
    SingleChoiceComboBoxFilteringSample: [0.29, 0.90]
    TextFieldWithIconToggleButton: [0.26, 0.45]
    TextFieldWithIconButton: [0.18, 0.41]
    Input · dumi: [0.08, 0.86]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 3 | [TextFieldMandatoryWithHelper](spark-catalog-textfieldmandatorywithhelper.md), [TextFieldWithCounter](spark-catalog-textfieldwithcounter.md), [TextFieldWithState](spark-catalog-textfieldwithstate.md) |
| 0.29 | 1 | [PlaceholderScenario](spark-catalog-placeholderscenario.md) |
| 0.29 | 1 | [TextFieldWithIcon](spark-catalog-textfieldwithicon.md) |
| 0.29 | 1 | [TextFieldWithPrefixSuffixButton](spark-catalog-textfieldwithprefixsuffixbutton.md) |
| 0.32 | 1 | [SingleChoiceComboBoxFilteringSample](spark-singlechoicecomboboxfilteringsample.md) |
| 0.32 | 1 | [TextFieldWithIconToggleButton](spark-catalog-textfieldwithicontogglebutton.md) |
| 0.32 | 1 | [TextFieldWithIconButton](spark-catalog-textfieldwithiconbutton.md) |
| 0.33 | 1 | [Input · dumi](../umijs-dumi/dumi-input.md) |
| 0.33 | 1 | [CheckboxSample](spark-catalog-checkboxsample.md) |
| 0.33 | 1 | [Input · playground-react](../tailwindlabs-headlessui/playground-react-input.md) |
| 0.33 | 1 | [AppIcon](spark-catalog-appicon.md) |
| 0.33 | 1 | [HiddenInput](../huntabyte-bits-ui/bits-ui-hiddeninput.md) |
| 0.33 | 2 | [MultiChoiceComboBoxSample](spark-multichoicecomboboxsample.md), [SingleChoiceComboBoxSample](spark-singlechoicecomboboxsample.md) |
| 0.33 | 2 | [LinkButton · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-linkbutton.md), [LinkButton · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-linkbutton.md) |
| 0.34 | 1 | [AllComponentsShowcase](catalog-allcomponentsshowcase.md) |
| 0.34 | 1 | [ComboBoxFilterScenario](spark-catalog-comboboxfilterscenario.md) |
| 0.34 | 1 | [TextFieldWithDropdown](spark-catalog-textfieldwithdropdown.md) |
| 0.34 | 1 | [TextFieldWithButton](spark-catalog-textfieldwithbutton.md) |
| 0.35 | 2 | [ButtonIntentScenario](spark-catalog-buttonintentscenario.md), [ButtonLoadingScenario](spark-catalog-buttonloadingscenario.md) |
| 0.35 | 1 | [SingleExampleShowcase](catalog-singleexampleshowcase.md) |
| 0.35 | 1 | [ChipSuggestion](spark-catalog-chipsuggestion.md) |
| 0.35 | 4 | [HorizontalRadioButtonCardGroupExample](spark-catalog-horizontalradiobuttoncardgroupexample.md), [RadioButtonCardWithoutToggleExample](spark-catalog-radiobuttoncardwithouttoggleexample.md), [SwitchCardListExample](spark-catalog-switchcardlistexample.md), [VerticalCheckboxCardGroupExample](spark-catalog-verticalcheckboxcardgroupexample.md) |
| 0.35 | 5 | [CustomItemsDropdown · spark-catalog](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-customitemsdropdown.md), [CustomItemsDropdown · spark-catalog](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-customitemsdropdown.md), [MultiSelectDropdown](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-multiselectdropdown.md), [SingleSelectDropdown · spark-catalog](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-singleselectdropdown.md), [SingleSelectDropdown · spark-catalog](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-singleselectdropdown.md) |
| 0.35 | 2 | [StepperAnimateScenario](spark-catalog-stepperanimatescenario.md), [StepperInputAnimateScenario](spark-catalog-stepperinputanimatescenario.md) |
| 0.36 | 1 | [BenchmarkIconsGrid](catalog-benchmarkiconsgrid.md) |
| 0.36 | 1 | [UploadProgressErrorExample](spark-catalog-uploadprogresserrorexample.md) |
| 0.36 | 1 | [ShakeErrorExample](spark-catalog-shakeerrorexample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/chips/ChipsExamples.kt`
- Read on 2026-12-04
- Fingerprint `f3c86904be22`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
