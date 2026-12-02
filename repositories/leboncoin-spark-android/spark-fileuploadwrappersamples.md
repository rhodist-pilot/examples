---
component: leboncoin/spark-android#spark/src/samples/kotlin/com/adevinta/spark/components/fileupload/FileUploadSamples.kt:FileUploadWrapperSamples
name: FileUploadWrapperSamples
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 75.28
dimensions:
  accessibility: 1
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.1
  i18n: null
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - element-access
  - few-runtime-dependencies
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/samples/kotlin/com/adevinta/spark/components/fileupload/FileUploadSamples.kt:FileUploadMultipleSamples
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/fileupload/FileUploadExamples.kt:MultipleFilesConcatenatedExample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/fileupload/FileUploadExamples.kt:MultipleFilesReplacedExample
  - leboncoin/spark-android#spark/src/samples/kotlin/com/adevinta/spark/components/fileupload/FileUploadSamples.kt:FileUploadCustomButtonSamples
  - leboncoin/spark-android#spark/src/samples/kotlin/com/adevinta/spark/components/fileupload/FileUploadSamples.kt:FileUploadSamples
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1a972539df39
---

# FileUploadWrapperSamples

[← all components](../../README.md) · 75.3 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title FileUploadWrapperSamples
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["FileUploadWrapperSamples"]{1.000, 1.000, 0.500, 0.100, 0.892, 0.333, 1.000, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 2 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 3 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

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

4 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Column                1 styles
├─ FileUploadPattern
│  └─ ButtonTinted    clickable  ·  1 styles
└─ VerticalSpacer
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **ButtonTinted** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ButtonTinted](spark-buttontinted.md) | — | 90.6 |
| [FileUploadPattern](spark-fileuploadpattern.md) | — | 80.7 |
| VerticalSpacer | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title FileUploadWrapperSamples
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FileUploadWrapperSamples: [0.93, 0.50] radius: 8, color: #1a7f37
    FileUploadMultipleSamples: [0.82, 0.58]
    MultipleFilesConcatenatedExample +1 tied: [0.51, 0.20]
    FileUploadCustomButtonSamples +1 tied: [0.44, 0.47]
    FilePreviewStatesSamples: [0.35, 0.43]
    ButtonCustomizationExample +1 tied: [0.29, 0.10]
    SingleFileUploadExample: [0.28, 0.10]
    FilePreviewStatesExample: [0.10, 0.10]
    UploadProgressErrorExample: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.04 | 1 | [FileUploadMultipleSamples](spark-fileuploadmultiplesamples.md) |
| 0.13 | 2 | [MultipleFilesConcatenatedExample](spark-catalog-multiplefilesconcatenatedexample.md), [MultipleFilesReplacedExample](spark-catalog-multiplefilesreplacedexample.md) |
| 0.15 | 2 | [FileUploadCustomButtonSamples](spark-fileuploadcustombuttonsamples.md), [FileUploadSamples](spark-fileuploadsamples.md) |
| 0.18 | 1 | [FilePreviewStatesSamples](spark-filepreviewstatessamples.md) |
| 0.20 | 2 | [ButtonCustomizationExample](spark-catalog-buttoncustomizationexample.md), [CustomButtonContentExample](spark-catalog-custombuttoncontentexample.md) |
| 0.20 | 1 | [SingleFileUploadExample](spark-catalog-singlefileuploadexample.md) |
| 0.25 | 1 | [FilePreviewStatesExample](spark-catalog-filepreviewstatesexample.md) |
| 0.25 | 1 | [UploadProgressErrorExample](spark-catalog-uploadprogresserrorexample.md) |
| 0.29 | 1 | [Colors](spark-core-colors.md) |
| 0.29 | 1 | [AllComponentsShowcase](catalog-allcomponentsshowcase.md) |
| 0.29 | 1 | [OnlineIndicator](spark-onlineindicator.md) |
| 0.30 | 1 | [SingleExampleShowcase](catalog-singleexampleshowcase.md) |
| 0.31 | 1 | [PreviewFileIcon](spark-previewfileicon.md) |
| 0.31 | 1 | [TextFieldWithIconButton](spark-catalog-textfieldwithiconbutton.md) |
| 0.31 | 1 | [TextFieldWithPrefixSuffixButton](spark-catalog-textfieldwithprefixsuffixbutton.md) |
| 0.31 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.31 | 5 | [CustomItemsDropdown · spark-catalog](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-customitemsdropdown.md), [CustomItemsDropdown · spark-catalog](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-customitemsdropdown.md), [MultiSelectDropdown](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-multiselectdropdown.md), [SingleSelectDropdown · spark-catalog](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-singleselectdropdown.md), [SingleSelectDropdown · spark-catalog](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-singleselectdropdown.md) |
| 0.31 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.31 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.31 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.31 | 1 | [RadioButtonCardWithoutToggleExample](spark-catalog-radiobuttoncardwithouttoggleexample.md) |
| 0.31 | 1 | [TextFieldWithIcon](spark-catalog-textfieldwithicon.md) |
| 0.31 | 3 | [BorderIllustrationView](../leboncoin-spark-ios/sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-cornerradiusillustrationview.md) |
| 0.32 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.32 | 1 | [LabeledSwitchGroupExample](spark-catalog-labeledswitchgroupexample.md) |
| 0.32 | 1 | [ShakeRetriggerExample](spark-catalog-shakeretriggerexample.md) |
| 0.32 | 1 | [ColorItemShape](../leboncoin-spark-ios/sparkdemo-coloritemshape.md) |
| 0.32 | 1 | [CounterComponentsExample](spark-catalog-countercomponentsexample.md) |
| 0.32 | 1 | [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/samples/kotlin/com/adevinta/spark/components/fileupload/FileUploadSamples.kt`
- Read on 2026-12-02
- Fingerprint `1a972539df39`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
