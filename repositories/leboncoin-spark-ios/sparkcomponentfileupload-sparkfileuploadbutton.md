---
component: leboncoin/spark-ios#Modules/Components/FileUpload/Sources/Core/Components/Button/View/Public/SparkFileUploadButton.swift:SparkFileUploadButton
name: SparkFileUploadButton
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 81.51
dimensions:
  accessibility: null
  api-design: 0.8055
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 1
  i18n: 0
  performance: 1
  resilience: 0.3
  security: 1
  testing: 0.54
  token-compliance: 1
  versioning: 1
findings: 8
failing:
  - accessibility-tests
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - input-naming
  - loading-state-handling
  - pluralization
  - style-overrides
similar:
  - leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/SwiftUI/Public/SparkTab.swift:SparkTab
  - leboncoin/spark-ios#Modules/Components/RadioButton/Sources/Core/View/SwiftUI/RadioButtonGroupView.swift:RadioButtonGroupView
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/View/SwiftUI/Deprecated/TextFieldView.swift:TextFieldView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/EnumConfigurationItemView.swift:OptionalEnumConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/EnumConfigurationItemView.swift:EnumConfigurationItemView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 5400d5d00ae8
---

# SparkFileUploadButton

[← all components](../../README.md) · 81.5 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkFileUploadButton
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkFileUploadButton"]{1.000, 0.805, 1.000, 0.540, 1.000, 1.000, 1.000, 0.000, 0.300, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 81% |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 2 of 4 | 54%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 30%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: files (ref), image (slot), label (slot). |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ZStack
└─ self
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [FileUploadComponentView](sparkdemo-fileuploadcomponentview.md) | 79.9 |

## How it compares

```mermaid
quadrantChart
    title SparkFileUploadButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkFileUploadButton: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkTab: [0.82, 0.47]
    RadioButtonGroupView: [0.56, 0.21]
    TextFieldView: [0.29, 0.33]
    OptionalEnumConfigurationItemView: [0.18, 0.38]
    EnumConfigurationItemView: [0.17, 0.41]
    TabView: [0.13, 0.42]
    ProgressTrackerView: [0.11, 0.37]
    BackLayerTransition: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [SparkTab](sparkcomponenttab-sparktab.md) |
| 0.34 | 1 | [RadioButtonGroupView](sparkcomponentradiobutton-radiobuttongroupview.md) |
| 0.37 | 1 | [TextFieldView](sparkcomponenttextinput-textfieldview.md) |
| 0.39 | 1 | [OptionalEnumConfigurationItemView](sparkdemo-optionalenumconfigurationitemview.md) |
| 0.39 | 1 | [EnumConfigurationItemView](sparkdemo-enumconfigurationitemview.md) |
| 0.39 | 1 | [TabView](sparkcomponenttab-tabview.md) |
| 0.40 | 1 | [ProgressTrackerView](sparkcomponentprogresstracker-progresstrackerview.md) |
| 0.40 | 1 | [BackLayerTransition](../leboncoin-spark-android/spark-catalog-backlayertransition.md) |
| 0.40 | 2 | [AlertDialog.Body](../leboncoin-spark-web/spark-ui-components-alertdialog-body.md), [Dialog.Body](../leboncoin-spark-web/spark-ui-components-dialog-body.md) |
| 0.41 | 1 | [ProgressBarView](sparkcomponentprogressbar-progressbarview.md) |
| 0.41 | 1 | [ThemeConfigurationItemView](sparkdemo-themeconfigurationitemview.md) |
| 0.41 | 1 | [SparkSegmentedControl](sparkcomponentsegmentedcontrol-sparksegmentedcontrol.md) |
| 0.41 | 1 | [SparkFileUploadDropzone](sparkcomponentfileupload-sparkfileuploaddropzone.md) |
| 0.41 | 1 | [Combobox.Trigger](../leboncoin-spark-web/spark-ui-components-combobox-trigger.md) |
| 0.41 | 1 | [Combobox.Empty](../leboncoin-spark-web/spark-ui-components-combobox-empty.md) |
| 0.41 | 1 | [FileUpload.PreviewImage](../leboncoin-spark-web/spark-ui-components-fileupload-previewimage.md) |
| 0.41 | 1 | [TransitionChild](../tailwindlabs-headlessui/headlessui-react-transitionchild.md) |
| 0.42 | 2 | [ProgressTrackerHorizontalView](sparkcomponentprogresstracker-progresstrackerhorizontalview.md), [ProgressTrackerVerticalView](sparkcomponentprogresstracker-progresstrackerverticalview.md) |
| 0.42 | 1 | [TextFieldAddons](sparkcomponenttextinput-textfieldaddons.md) |
| 0.42 | 1 | [WaToast](../shoelace-style-webawesome/awesome-me-webawesome-watoast.md) |
| 0.42 | 1 | [Drawer.Body](../leboncoin-spark-web/spark-ui-components-drawer-body.md) |
| 0.42 | 1 | [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md) |
| 0.42 | 1 | [SparkSegmentedControlItem](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitem.md) |
| 0.42 | 1 | [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) |
| 0.42 | 1 | [HomeSlider](../huntabyte-bits-ui/docs-homeslider.md) |
| 0.42 | 1 | [DemoCodeContainer](../huntabyte-bits-ui/docs-democodecontainer.md) |
| 0.42 | 1 | [SparkTabItem](sparkcomponenttab-sparktabitem.md) |
| 0.43 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.43 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.43 | 1 | [SparkStepper](sparkcomponentstepper-sparkstepper.md) |
| 0.43 | 1 | [Select.Trigger](../leboncoin-spark-web/spark-ui-components-select-trigger.md) |
| 0.43 | 1 | [DynamicTypeConfigurationItemView](sparkdemo-dynamictypeconfigurationitemview.md) |
| 0.43 | 1 | [TextFieldAddon](sparkcomponenttextinput-textfieldaddon.md) |
| 0.43 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-tabs-tabspopoverabstraction-popover.md) |
| 0.43 | 1 | [FileUpload.Trigger](../leboncoin-spark-web/spark-ui-components-fileupload-trigger.md) |
| 0.43 | 1 | [BackdropStack](../leboncoin-spark-android/spark-catalog-backdropstack.md) |
| 0.43 | 1 | [SubItem](../huntabyte-bits-ui/docs-subitem.md) |
| 0.43 | 1 | [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/FileUpload/Sources/Core/Components/Button/View/Public/SparkFileUploadButton.swift`
- Read on 2026-12-02
- Fingerprint `5400d5d00ae8`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
