---
component: leboncoin/spark-ios#Modules/Components/Switch/Sources/Core/View/SwiftUI/SwitchView.swift:SwitchView
name: SwitchView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 73.07
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9667
  composition: 0.375
  dependencies: 1
  documentation: 0.5714
  i18n: 0
  performance: 1
  resilience: 0
  security: 1
  testing: 0.5
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - accessibility-tests
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - input-naming
  - pluralization
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/RadioButton/Sources/Core/View/SwiftUI/RadioButtonGroupView.swift:RadioButtonGroupView
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/SwiftUI/ProgressTrackerHorizontalView.swift:ProgressTrackerHorizontalView
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/SwiftUI/ProgressTrackerVerticalView.swift:ProgressTrackerVerticalView
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/Deprecated/ProgressBarView.swift:ProgressBarView
  - leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/Deprecated/SwiftUI/TabSingleItemDeprecated.swift:TabSingleItemDeprecated
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 9f9b0d946105
---

# SwitchView

[← all components](../../README.md) · 73.1 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SwitchView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SwitchView"]{1.000, 0.800, 0.571, 0.500, 1.000, 0.967, 1.000, 0.000, 0.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 2 of 2 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 97% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: isOn (ref). |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
HStack      disabled="(dynamic)"  ·  1 styles
└─ ForEach
   └─ self  for each item
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SwitchView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SwitchView: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioButtonGroupView: [0.82, 0.23]
    ProgressTrackerHorizontalView +1 tied: [0.63, 0.66]
    ProgressBarView: [0.56, 0.90]
    TabSingleItemDeprecated: [0.51, 0.82]
    SparkFileUploadPreviewGroup: [0.34, 0.37]
    ProgressTrackerView: [0.19, 0.51]
    RadioButtonView: [0.14, 0.88]
    AdaptativeStackIllustrationView: [0.08, 0.58]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [RadioButtonGroupView](sparkcomponentradiobutton-radiobuttongroupview.md) |
| 0.34 | 2 | [ProgressTrackerHorizontalView](sparkcomponentprogresstracker-progresstrackerhorizontalview.md), [ProgressTrackerVerticalView](sparkcomponentprogresstracker-progresstrackerverticalview.md) |
| 0.34 | 1 | [ProgressBarView](sparkcomponentprogressbar-progressbarview.md) |
| 0.34 | 1 | [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md) |
| 0.35 | 1 | [SparkFileUploadPreviewGroup](sparkcomponentfileupload-sparkfileuploadpreviewgroup.md) |
| 0.36 | 1 | [ProgressTrackerView](sparkcomponentprogresstracker-progresstrackerview.md) |
| 0.37 | 1 | [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) |
| 0.37 | 1 | [AdaptativeStackIllustrationView](sparkdemo-adaptativestackillustrationview.md) |
| 0.37 | 1 | [SparkInputOTP](sparkcomponentinputotp-sparkinputotp.md) |
| 0.37 | 2 | [SparkCheckboxGroup](sparkcomponentselectioncontrols-sparkcheckboxgroup.md), [SparkRadioGroup](sparkcomponentselectioncontrols-sparkradiogroup.md) |
| 0.38 | 1 | [RatingDisplay.Stars](../leboncoin-spark-web/spark-ui-components-ratingdisplay-stars.md) |
| 0.38 | 1 | [Skeleton.Line](../leboncoin-spark-web/spark-ui-components-skeleton-line.md) |
| 0.38 | 1 | [TabView](sparkcomponenttab-tabview.md) |
| 0.38 | 1 | [SpinnerView](sparkcomponentspinner-spinnerview.md) |
| 0.39 | 1 | [SparkTab](sparkcomponenttab-sparktab.md) |
| 0.39 | 1 | [Combobox.SelectedItems](../leboncoin-spark-web/spark-ui-components-combobox-selecteditems.md) |
| 0.39 | 1 | [TextFieldCommonContentSideConfigurationView](sparkdemo-textfieldcommoncontentsideconfigurationview.md) |
| 0.39 | 1 | [SparkSpinner](sparkcomponentspinner-sparkspinner.md) |
| 0.39 | 1 | [SparkSegmentedControl](sparkcomponentsegmentedcontrol-sparksegmentedcontrol.md) |
| 0.40 | 2 | [InputGroup.LeadingAddon](../leboncoin-spark-web/spark-ui-components-inputgroup-leadingaddon.md), [InputGroup.TrailingAddon](../leboncoin-spark-web/spark-ui-components-inputgroup-trailingaddon.md) |
| 0.40 | 1 | [ConfiguredBottomSheet](../leboncoin-spark-android/spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-configuredbottomsheet.md) |
| 0.40 | 1 | [FormField.StateMessage](../leboncoin-spark-web/spark-ui-components-formfield-statemessage.md) |
| 0.40 | 1 | [TagView](sparkcomponenttag-tagview.md) |
| 0.40 | 1 | [Skeleton.Avatar](../ant-design-ant-design/antd-skeleton-avatar.md) |
| 0.41 | 1 | [ListBody](../ant-design-ant-design/antd-listbody.md) |
| 0.41 | 1 | [Toaster](../timolins-react-hot-toast/react-hot-toast-toaster.md) |
| 0.41 | 1 | [WaSkeleton](../shoelace-style-webawesome/awesome-me-webawesome-waskeleton.md) |
| 0.41 | 1 | [HomeSlider](../huntabyte-bits-ui/docs-homeslider.md) |
| 0.41 | 1 | [Stepper.Input](../leboncoin-spark-web/spark-ui-components-stepper-input.md) |
| 0.41 | 1 | [TagList](../acme-design-system/acmetag-taglist.md) |
| 0.41 | 1 | [OnlineIndicator](../leboncoin-spark-android/spark-onlineindicator.md) |
| 0.41 | 1 | [TextFieldAddons](sparkcomponenttextinput-textfieldaddons.md) |
| 0.41 | 1 | [DataTable](../tusen-ai-naive-ui/naive-ui-datatable.md) |
| 0.41 | 1 | [NzMessageContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) |
| 0.42 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.42 | 1 | [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md) |
| 0.42 | 1 | [Dropdown.Divider](../leboncoin-spark-web/spark-ui-components-dropdown-divider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Switch/Sources/Core/View/SwiftUI/SwitchView.swift`
- Read on 2026-12-02
- Fingerprint `9f9b0d946105`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
