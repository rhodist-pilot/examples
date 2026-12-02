---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/fileupload/FileUploadExamples.kt:CustomButtonContentExample
name: CustomButtonContentExample
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 57.5
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9639
  composition: 0.375
  dependencies: 1
  documentation: 0.1
  i18n: null
  performance: 0.3334
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - error-containment
  - few-runtime-dependencies
  - state-coverage
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/fileupload/FileUploadExamples.kt:ButtonCustomizationExample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/fileupload/FileUploadExamples.kt:SingleFileUploadExample
  - leboncoin/spark-android#spark/src/samples/kotlin/com/adevinta/spark/components/fileupload/FileUploadSamples.kt:FileUploadCustomButtonSamples
  - leboncoin/spark-android#spark/src/samples/kotlin/com/adevinta/spark/components/fileupload/FileUploadSamples.kt:FileUploadSamples
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/fileupload/FileUploadExamples.kt:FilePreviewStatesExample
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 9d77af31954c
---

# CustomButtonContentExample

[← all components](../../README.md) · 57.5 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title CustomButtonContentExample
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["CustomButtonContentExample"]{1.000, 0.500, 0.100, 0.000, 0.333, 0.964, 1.000, 0.500, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 96% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 50% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Column             1 styles
├─ VerticalSpacer
└─ VerticalSpacer
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| VerticalSpacer | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [ButtonCustomizationExample](spark-catalog-buttoncustomizationexample.md) | identical |

## How it compares

```mermaid
quadrantChart
    title CustomButtonContentExample
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CustomButtonContentExample +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    SingleFileUploadExample: [0.82, 0.50]
    FileUploadCustomButtonSamples +1 tied: [0.38, 0.81]
    FilePreviewStatesExample: [0.26, 0.50]
    FilePreviewStatesSamples: [0.25, 0.78]
    MultipleFilesConcatenatedExample +1 tied: [0.24, 0.59]
    UploadProgressErrorExample: [0.23, 0.50]
    FileUploadWrapperSamples: [0.10, 0.84]
    FileUploadMultipleSamples: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [ButtonCustomizationExample](spark-catalog-buttoncustomizationexample.md) |
| 0.01 | 1 | [SingleFileUploadExample](spark-catalog-singlefileuploadexample.md) |
| 0.12 | 2 | [FileUploadCustomButtonSamples](spark-fileuploadcustombuttonsamples.md), [FileUploadSamples](spark-fileuploadsamples.md) |
| 0.16 | 1 | [FilePreviewStatesExample](spark-catalog-filepreviewstatesexample.md) |
| 0.16 | 1 | [FilePreviewStatesSamples](spark-filepreviewstatessamples.md) |
| 0.16 | 2 | [MultipleFilesConcatenatedExample](spark-catalog-multiplefilesconcatenatedexample.md), [MultipleFilesReplacedExample](spark-catalog-multiplefilesreplacedexample.md) |
| 0.16 | 1 | [UploadProgressErrorExample](spark-catalog-uploadprogresserrorexample.md) |
| 0.20 | 1 | [FileUploadWrapperSamples](spark-fileuploadwrappersamples.md) |
| 0.20 | 1 | [FileUploadMultipleSamples](spark-fileuploadmultiplesamples.md) |
| 0.26 | 1 | [ComboBoxFilterScenario](spark-catalog-comboboxfilterscenario.md) |
| 0.27 | 2 | [MultiChoiceComboBoxSample](spark-multichoicecomboboxsample.md), [SingleChoiceComboBoxSample](spark-singlechoicecomboboxsample.md) |
| 0.27 | 1 | [Track](spark-track.md) |
| 0.27 | 1 | [Colors](spark-core-colors.md) |
| 0.28 | 1 | [AllComponentsShowcase](catalog-allcomponentsshowcase.md) |
| 0.28 | 1 | [OnlineIndicator](spark-onlineindicator.md) |
| 0.29 | 1 | [SingleChoiceComboBoxFilteringSample](spark-singlechoicecomboboxfilteringsample.md) |
| 0.29 | 2 | [ImageContent · spark-catalog](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-imagecontent.md), [ImageContent · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-imagecontent.md) |
| 0.29 | 1 | [SingleExampleShowcase](catalog-singleexampleshowcase.md) |
| 0.29 | 1 | [PreviewFileIcon](spark-previewfileicon.md) |
| 0.29 | 5 | [CustomItemsDropdown · spark-catalog](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-customitemsdropdown.md), [CustomItemsDropdown · spark-catalog](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-customitemsdropdown.md), [MultiSelectDropdown](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-multiselectdropdown.md), [SingleSelectDropdown · spark-catalog](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-singleselectdropdown.md), [SingleSelectDropdown · spark-catalog](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-singleselectdropdown.md) |
| 0.29 | 2 | [StepperAnimateScenario](spark-catalog-stepperanimatescenario.md), [StepperInputAnimateScenario](spark-catalog-stepperinputanimatescenario.md) |
| 0.30 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.30 | 1 | [RadioButtonCardWithoutToggleExample](spark-catalog-radiobuttoncardwithouttoggleexample.md) |
| 0.30 | 3 | [BorderIllustrationView](../leboncoin-spark-ios/sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-cornerradiusillustrationview.md) |
| 0.30 | 1 | [LabeledSwitchGroupExample](spark-catalog-labeledswitchgroupexample.md) |
| 0.30 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.30 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.30 | 1 | [FormValidityState](../radix-ui-primitives/radix-ui-react-form-formvaliditystate.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/fileupload/FileUploadExamples.kt`
- Read on 2026-12-02
- Fingerprint `9d77af31954c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
