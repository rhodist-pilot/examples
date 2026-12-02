---
component: leboncoin/spark-android#spark/src/samples/kotlin/com/adevinta/spark/samples/components/combobox/ComboBoxSamples.kt:SingleChoiceComboBoxSample
name: SingleChoiceComboBoxSample
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 67.64
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.1
  i18n: null
  performance: 0.3334
  resilience: 0
  security: 1
  testing: 0.86
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - component-description
  - composed-content
  - element-access
  - error-containment
  - few-runtime-dependencies
  - loading-state-handling
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/samples/kotlin/com/adevinta/spark/samples/components/combobox/ComboBoxSamples.kt:MultiChoiceComboBoxSample
  - leboncoin/spark-android#spark/src/samples/kotlin/com/adevinta/spark/samples/components/combobox/ComboBoxSamples.kt:SingleChoiceComboBoxFilteringSample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/text/DropdownExamples.kt:CustomItemsDropdown
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/textfields/DropdownExamples.kt:CustomItemsDropdown
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/text/DropdownExamples.kt:MultiSelectDropdown
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 59df44807904
---

# SingleChoiceComboBoxSample

[← all components](../../README.md) · 67.6 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SingleChoiceComboBoxSample
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SingleChoiceComboBoxSample"]{1.000, 0.500, 0.100, 0.860, 0.333, 1.000, 1.000, 0.000, 0.375, 1.000}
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
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SingleChoiceComboBox  1 styles
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SingleChoiceComboBox](spark-singlechoicecombobox.md) | — | 87.3 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [MultiChoiceComboBoxSample](spark-multichoicecomboboxsample.md) | identical |

## How it compares

```mermaid
quadrantChart
    title SingleChoiceComboBoxSample
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SingleChoiceComboBoxSample +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    SingleChoiceComboBoxFilteringSample: [0.82, 0.50]
    CustomItemsDropdown · spark-catalog +4 tied: [0.61, 0.28]
    StepperAnimateScenario +1 tied: [0.61, 0.19]
    ComboBoxFilterScenario: [0.24, 0.19]
    IllustrationContent · spark-catalog +1 tied: [0.12, 0.13]
    IconsTabsSample +4 tied: [0.12, 0.28]
    AppIcon: [0.12, 0.10]
    FileUploadPreviewImageViewer: [0.08, 0.71]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [MultiChoiceComboBoxSample](spark-multichoicecomboboxsample.md) |
| 0.10 | 1 | [SingleChoiceComboBoxFilteringSample](spark-singlechoicecomboboxfilteringsample.md) |
| 0.12 | 5 | [CustomItemsDropdown · spark-catalog](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-customitemsdropdown.md), [CustomItemsDropdown · spark-catalog](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-customitemsdropdown.md), [MultiSelectDropdown · spark-catalog](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-multiselectdropdown.md), [SingleSelectDropdown · spark-catalog](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-singleselectdropdown.md), [SingleSelectDropdown · spark-catalog](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-singleselectdropdown.md) |
| 0.12 | 2 | [StepperAnimateScenario](spark-catalog-stepperanimatescenario.md), [StepperInputAnimateScenario](spark-catalog-stepperinputanimatescenario.md) |
| 0.16 | 1 | [ComboBoxFilterScenario](spark-catalog-comboboxfilterscenario.md) |
| 0.17 | 2 | [IllustrationContent · spark-catalog](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-illustrationcontent.md), [IllustrationContent · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-illustrationcontent.md) |
| 0.17 | 5 | [IconsTabsSample](spark-catalog-iconstabssample.md), [MultiSelectDropdown · spark-catalog](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-multiselectdropdown.md), [ScrollableTabsSample](spark-catalog-scrollabletabssample.md), [TabSimpleSample](spark-catalog-tabsimplesample.md), [TabWithBadgeSample](spark-catalog-tabwithbadgesample.md) |
| 0.17 | 1 | [AppIcon](spark-catalog-appicon.md) |
| 0.18 | 1 | [FileUploadPreviewImageViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewimageviewer.md) |
| 0.18 | 1 | [Example](spark-catalog-example.md) |
| 0.19 | 1 | [ConfiguratorComponentScreen](spark-catalog-configuratorcomponentscreen.md) |
| 0.20 | 1 | [TrackScrollJank](spark-catalog-trackscrolljank.md) |
| 0.20 | 5 | [LegacyClient](../sveltejs-svelte/svelte-legacyclient.md), [LegacyServer](../sveltejs-svelte/svelte-legacyserver.md), [Migrate](../sveltejs-svelte/svelte-migrate.md), [Print](../sveltejs-svelte/svelte-print.md), [Server](../sveltejs-svelte/svelte-server.md) |
| 0.20 | 1 | [CheckboxCardImageContentExample](spark-catalog-checkboxcardimagecontentexample.md) |
| 0.21 | 1 | [FileUploadPreviewWebViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewwebviewer.md) |
| 0.21 | 3 | [AccordionDemoMultiple](../huntabyte-bits-ui/docs-accordiondemomultiple.md), [AccordionDemoSingle](../huntabyte-bits-ui/docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.21 | 1 | [ButtonDemo](../huntabyte-bits-ui/docs-buttondemo.md) |
| 0.21 | 1 | [ChangeSelectedNavControllerOnPageChange](spark-catalog-changeselectednavcontrolleronpagechange.md) |
| 0.21 | 1 | [BitsConfig](../huntabyte-bits-ui/bits-ui-bitsconfig.md) |
| 0.22 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](spark-catalog-navigationtrackingsideeffect.md) |
| 0.22 | 1 | [CodeHighlighter](../ant-design-x/ant-design-x-codehighlighter.md) |
| 0.22 | 1 | [CatchAllPage](../tailwindlabs-headlessui/playground-react-catchallpage.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/samples/kotlin/com/adevinta/spark/samples/components/combobox/ComboBoxSamples.kt`
- Read on 2026-12-02
- Fingerprint `59df44807904`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
