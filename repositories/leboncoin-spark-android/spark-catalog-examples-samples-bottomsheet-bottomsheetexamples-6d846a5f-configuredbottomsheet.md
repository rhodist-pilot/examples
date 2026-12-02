---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/bottomsheet/BottomSheetExamples.kt:ConfiguredBottomSheet
name: ConfiguredBottomSheet
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 54.77
dimensions:
  accessibility: null
  api-design: 0.75
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.0714
  i18n: 0
  performance: 0.3334
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - input-documentation
  - loading-state-handling
  - pluralization
  - state-coverage
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/bottomsheet/BottomSheetConfigurator.kt:ImageContent
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/bottomsheet/BottomSheetExamples.kt:ImageContent
  - leboncoin/spark-android#spark/src/samples/kotlin/com/adevinta/spark/samples/components/combobox/ComboBoxSamples.kt:SingleChoiceComboBoxFilteringSample
  - huntabyte/bits-ui#docs/src/lib/components/demos/slider-demo-custom-steps.svelte:SliderDemoCustomSteps
  - leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/Deprecated/SpinnerView.swift:SpinnerView
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f3f32c78910e
---

# ConfiguredBottomSheet

[← all components](../../README.md) · 54.8 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title ConfiguredBottomSheet
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ConfiguredBottomSheet"]{1.000, 0.750, 0.071, 0.000, 0.333, 1.000, 1.000, 0.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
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
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: bottomSheetContentExample, isDragHandlerEnabled, bottomSheetState. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 2 deep: 0 interactive, 5 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Box                     2 styles, 1 hardcoded
BottomSheet             when openBottomSheet is true
├─ TextContent          when bottomSheetContentExample is 'Text'
├─ ImageContent         when bottomSheetContentExample is 'Image'
├─ IllustrationContent  when bottomSheetContentExample is 'Illustration'
└─ ListContent          when bottomSheetContentExample is 'List'
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Box** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [BottomSheet](spark-bottomsheet.md) | — | 80.7 |
| IllustrationContent | — | _not audited_ |
| ImageContent | — | _not audited_ |
| ListContent | — | _not audited_ |
| TextContent | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ConfiguredBottomSheet
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ConfiguredBottomSheet: [0.93, 0.50] radius: 8, color: #1a7f37
    ImageContent · spark-catalog +1 tied: [0.82, 0.54]
    SingleChoiceComboBoxFilteringSample: [0.42, 0.71]
    SliderDemoCustomSteps: [0.40, 0.50]
    SpinnerView: [0.24, 0.72]
    OnlineIndicator: [0.21, 0.90]
    ComboboxPageScrollTest: [0.21, 0.69]
    ComboBoxFilterScenario: [0.09, 0.50]
    IllustrationContent · spark-catalog +1 tied: [0.08, 0.46]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 2 | [ImageContent · spark-catalog](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-imagecontent.md), [ImageContent · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-imagecontent.md) |
| 0.28 | 1 | [SingleChoiceComboBoxFilteringSample](spark-singlechoicecomboboxfilteringsample.md) |
| 0.28 | 1 | [SliderDemoCustomSteps](../huntabyte-bits-ui/docs-sliderdemocustomsteps.md) |
| 0.29 | 1 | [SpinnerView](../leboncoin-spark-ios/sparkcomponentspinner-spinnerview.md) |
| 0.29 | 1 | [OnlineIndicator](spark-onlineindicator.md) |
| 0.29 | 1 | [ComboboxPageScrollTest](../sveltejs-kit/tests-comboboxpagescrolltest.md) |
| 0.30 | 1 | [ComboBoxFilterScenario](spark-catalog-comboboxfilterscenario.md) |
| 0.30 | 2 | [IllustrationContent · spark-catalog](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-illustrationcontent.md), [IllustrationContent · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-illustrationcontent.md) |
| 0.30 | 2 | [MultiChoiceComboBoxSample](spark-multichoicecomboboxsample.md), [SingleChoiceComboBoxSample](spark-singlechoicecomboboxsample.md) |
| 0.30 | 4 | [SliderDemoMultiple](../huntabyte-bits-ui/docs-sliderdemomultiple.md), [SliderDemoThumbLabels](../huntabyte-bits-ui/docs-sliderdemothumblabels.md), [SliderDemoTickLabels](../huntabyte-bits-ui/docs-sliderdemoticklabels.md), [SliderDemoTicks](../huntabyte-bits-ui/docs-sliderdemoticks.md) |
| 0.30 | 1 | [SingleExampleShowcase](catalog-singleexampleshowcase.md) |
| 0.31 | 1 | [AllComponentsShowcase](catalog-allcomponentsshowcase.md) |
| 0.31 | 1 | [SparkSpinner](../leboncoin-spark-ios/sparkcomponentspinner-sparkspinner.md) |
| 0.31 | 1 | [ContextMenuRapidTest](../sveltejs-kit/tests-contextmenurapidtest.md) |
| 0.31 | 1 | [PlaceholderScenario](spark-catalog-placeholderscenario.md) |
| 0.31 | 1 | [Loader](../wobsoriano-svelte-sonner/svelte-sonner-loader.md) |
| 0.32 | 1 | [WaButtonGroup](../shoelace-style-webawesome/awesome-me-webawesome-wabuttongroup.md) |
| 0.32 | 1 | [FileUploadPreviewWebViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewwebviewer.md) |
| 0.32 | 2 | [ButtonCustomizationExample](spark-catalog-buttoncustomizationexample.md), [CustomButtonContentExample](spark-catalog-custombuttoncontentexample.md) |
| 0.32 | 1 | [WaSkeleton](../shoelace-style-webawesome/awesome-me-webawesome-waskeleton.md) |
| 0.32 | 1 | [SingleFileUploadExample](spark-catalog-singlefileuploadexample.md) |
| 0.32 | 1 | [ColorItemShape](../leboncoin-spark-ios/sparkdemo-coloritemshape.md) |
| 0.32 | 5 | [CustomItemsDropdown · spark-catalog](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-customitemsdropdown.md), [CustomItemsDropdown · spark-catalog](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-customitemsdropdown.md), [MultiSelectDropdown](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-multiselectdropdown.md), [SingleSelectDropdown · spark-catalog](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-singleselectdropdown.md), [SingleSelectDropdown · spark-catalog](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-singleselectdropdown.md) |
| 0.32 | 1 | [RadioButtonCardWithoutToggleExample](spark-catalog-radiobuttoncardwithouttoggleexample.md) |
| 0.32 | 2 | [StepperAnimateScenario](spark-catalog-stepperanimatescenario.md), [StepperInputAnimateScenario](spark-catalog-stepperinputanimatescenario.md) |
| 0.32 | 1 | [FormValidityState](../radix-ui-primitives/radix-ui-react-form-formvaliditystate.md) |
| 0.32 | 1 | [LabeledSwitchGroupExample](spark-catalog-labeledswitchgroupexample.md) |
| 0.32 | 1 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/bottomsheet/BottomSheetExamples.kt`
- Read on 2026-12-02
- Fingerprint `f3f32c78910e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
