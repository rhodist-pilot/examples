---
component: leboncoin/spark-ios#Modules/Components/Slider/Sources/Core/View/UIKit/SparkUISlider.swift:SteppedSlider
name: SteppedSlider
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 78.47
dimensions:
  accessibility: 0.6923
  api-design: 1
  code-quality: 0.9592
  composition: 0.5
  dependencies: 1
  documentation: 0.4
  i18n: 1
  performance: 1
  resilience: null
  security: 1
  testing: 0.4154
  token-compliance: 1
  versioning: 1
findings: 8
failing:
  - accessibility-tests
  - component-description
  - edge-case-coverage
  - form-field-name
  - form-integration
  - interaction-tests
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/scenarios/components/IconButtonScenarios.kt:IconButtonBellShakeScenario
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerAccessibilityUIControl.swift:ProgressTrackerAccessibilityUIControl
  - ant-design/ant-design#components/color-picker/components/PanelPresets.tsx:PanelPresets
  - ant-design/ant-design#components/date-picker/PickerButton.tsx:PickerButton
  - ant-design/ant-design#components/modal/components/NormalCancelBtn.tsx:NormalCancelBtn
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: d32dd7c5a109
---

# SteppedSlider

[← all components](../../README.md) · 78.5 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SteppedSlider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SteppedSlider"]{0.692, 1.000, 1.000, 0.400, 0.415, 1.000, 0.959, 1.000, 1.000, 0.500, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 · 1 could not be checked | 69%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 3 of 5 | 40%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 42%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 96% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 50% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UISlider
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **UISlider** — Interactive, with no accessible name.
- (!) **UISlider** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SteppedSlider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SteppedSlider: [0.93, 0.50] radius: 8, color: #1a7f37
    IconButtonBellShakeScenario: [0.82, 0.20]
    ProgressTrackerAccessibilityUIControl: [0.80, 0.44]
    PanelPresets: [0.75, 0.10]
    PickerButton: [0.74, 0.33]
    NormalCancelBtn +1 tied: [0.49, 0.11]
    CloseButton: [0.38, 0.21]
    SparkUIProgressBarIndeterminate: [0.35, 0.73]
    ComponentItemWidthPreview: [0.08, 0.34]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |
| 0.24 | 1 | [ProgressTrackerAccessibilityUIControl](spark-progresstrackeraccessibilityuicontrol.md) |
| 0.24 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.24 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.25 | 2 | [NormalCancelBtn](../ant-design-ant-design/antd-normalcancelbtn.md), [NormalOkBtn](../ant-design-ant-design/antd-normalokbtn.md) |
| 0.26 | 1 | [CloseButton](../tailwindlabs-headlessui/headlessui-react-closebutton.md) |
| 0.26 | 1 | [SparkUIProgressBarIndeterminate](spark-sparkuiprogressbarindeterminate.md) |
| 0.27 | 1 | [ComponentItemWidthPreview](../leboncoin-spark-android/spark-catalog-componentitemwidthpreview.md) |
| 0.27 | 1 | [IconContext](../haruaki07-phosphor-svelte/i/phosphor-svelte-iconcontext.md) |
| 0.28 | 1 | [TextFieldUIView](spark-textfielduiview.md) |
| 0.28 | 3 | [ButtonUISpinner](spark-buttonuispinner.md), [IconButtonUIView](spark-iconbuttonuiview.md), [SegmentedGaugeSegmentMarkerUIView](spark-segmentedgaugesegmentmarkeruiview.md) |
| 0.28 | 1 | [Portal](../huntabyte-bits-ui/bits-ui-portal.md) |
| 0.28 | 1 | [Input · dumi](../umijs-dumi/dumi-input.md) |
| 0.28 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.28 | 1 | [SparkUIProgressBar](spark-sparkuiprogressbar.md) |
| 0.28 | 3 | [AccordionDemoMultiple](../huntabyte-bits-ui/docs-accordiondemomultiple.md), [AccordionDemoSingle](../huntabyte-bits-ui/docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.28 | 1 | [Input · playground-react](../tailwindlabs-headlessui/playground-react-input.md) |
| 0.28 | 1 | [ButtonDemo](../huntabyte-bits-ui/docs-buttondemo.md) |
| 0.28 | 1 | [Dropdown](../tusen-ai-naive-ui/naive-ui-dropdown.md) |
| 0.28 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.28 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.28 | 1 | [CarouselItem](../tusen-ai-naive-ui/naive-ui-carouselitem.md) |
| 0.28 | 1 | [NzCardTab](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcardtab.md) |
| 0.28 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.28 | 3 | [FileUploadPreviewPDFViewer](sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.29 | 1 | [A](../huntabyte-bits-ui/docs-a.md) |
| 0.29 | 1 | [DropdownMenuDemoTransition](../huntabyte-bits-ui/docs-dropdownmenudemotransition.md) |
| 0.29 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.29 | 2 | [DialogOpenOnMountTest](../sveltejs-kit/tests-dialogopenonmounttest.md), [PopoverDemoTransition](../huntabyte-bits-ui/docs-popoverdemotransition.md) |
| 0.29 | 1 | [TextEditorUIView](spark-texteditoruiview.md) |
| 0.29 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.29 | 1 | [ButtonStaticScenario](../leboncoin-spark-android/spark-catalog-buttonstaticscenario.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Slider/Sources/Core/View/UIKit/SparkUISlider.swift`
- Read on 2026-12-02
- Fingerprint `d32dd7c5a109`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
