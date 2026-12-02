---
component: leboncoin/spark-ios#Modules/Components/InputOTP/Sources/Core/View/Public/SparkInputOTP.swift:SparkInputOTP
name: SparkInputOTP
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 71.97
dimensions:
  accessibility: 0.8125
  api-design: 0.8571
  code-quality: 1
  composition: 0.5
  dependencies: 1
  documentation: 0.7857
  i18n: 0
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0.4462
  token-compliance: 0.5
  versioning: 1
findings: 15
failing:
  - accessibility-tests
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - input-naming
  - interaction-tests
  - keyboard-operability
  - pluralization
  - semantic-elements
  - spacing-tokens
  - style-overrides
  - translatable-text
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Switch/Sources/Core/View/SwiftUI/SwitchView.swift:SwitchView
  - leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Input/View/SparkRatingInput.swift:SparkRatingInput
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextEditor/View/SwiftUI/SparkTextEditor.swift:SparkTextEditor
  - leboncoin/spark-ios#Modules/Components/RadioButton/Sources/Core/View/SwiftUI/RadioButtonGroupView.swift:RadioButtonGroupView
  - leboncoin/spark-ios#Modules/Components/FileUpload/Sources/Core/Components/PreviewGroup/View/SparkFileUploadPreviewGroup.swift:SparkFileUploadPreviewGroup
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 9cade997d9d6
---

# SparkInputOTP

[← all components](../../README.md) · 72.0 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkInputOTP
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkInputOTP"]{0.813, 0.500, 0.857, 0.786, 0.446, 1.000, 1.000, 1.000, 0.000, 0.500, 0.500, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 5 · 1 could not be checked | 81% |
| Design Token Compliance | 0.12 | 60% | 2 of 3 | 50%, below threshold |
| API Design | 0.10 | 70% | 4 of 6 | 86% |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 5 | 45%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 50% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: value (ref). |
| Keyboard operability | Accessibility | 50% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 4 deep: 2 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ZStack          accessibilityIdentifier="(dynamic)"  ·  accessibilityElement="combine"  ·  accessibilityValue="(dynamic)"  ·  trait.updatesFrequently="true"  ·  trait.allowsDirectInteraction="true"
├─ TextField    name ""  ·  disabled="(dynamic)"  ·  1 styles
└─ SparkHStack  1 styles
   └─ ForEach
      ├─ self   when digits.showSeparator(…) is true
      └─ self   for each item
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **TextField** — Responds to pointer input but not to the keyboard.
- (i) **TextField** — Text written directly into the component, not through translation.
- (!) **SparkHStack** — Interactive, with no accessible name.
- (!) **SparkHStack** — Responds to pointer input but not to the keyboard.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkHStack](sparkcommon-sparkhstack.md) | — | 69.5 |

## How it compares

```mermaid
quadrantChart
    title SparkInputOTP
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkInputOTP: [0.93, 0.50] radius: 8, color: #1a7f37
    SwitchView: [0.82, 0.55]
    SparkRatingInput: [0.35, 0.34]
    SparkTextEditor: [0.24, 0.52]
    RadioButtonGroupView: [0.24, 0.10]
    SparkFileUploadPreviewGroup: [0.21, 0.34]
    TextFieldConfigurationItemView: [0.10, 0.86]
    SparkSegmentedControl: [0.08, 0.87]
    TextFieldAddons: [0.08, 0.34]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.37 | 1 | [SwitchView](sparkcomponentswitch-switchview.md) |
| 0.45 | 1 | [SparkRatingInput](sparkcomponentrating-sparkratinginput.md) |
| 0.47 | 1 | [SparkTextEditor](sparkcomponenttextinput-sparktexteditor.md) |
| 0.47 | 1 | [RadioButtonGroupView](sparkcomponentradiobutton-radiobuttongroupview.md) |
| 0.47 | 1 | [SparkFileUploadPreviewGroup](sparkcomponentfileupload-sparkfileuploadpreviewgroup.md) |
| 0.49 | 1 | [TextFieldConfigurationItemView](sparkdemo-textfieldconfigurationitemview.md) |
| 0.49 | 1 | [SparkSegmentedControl](sparkcomponentsegmentedcontrol-sparksegmentedcontrol.md) |
| 0.49 | 1 | [TextFieldAddons](sparkcomponenttextinput-textfieldaddons.md) |
| 0.49 | 1 | [PickerConfigurationItemView](sparkdemo-pickerconfigurationitemview.md) |
| 0.50 | 2 | [ProgressTrackerHorizontalView](sparkcomponentprogresstracker-progresstrackerhorizontalview.md), [ProgressTrackerVerticalView](sparkcomponentprogresstracker-progresstrackerverticalview.md) |
| 0.50 | 1 | [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md) |
| 0.51 | 1 | [OptionalPickerConfigurationItemView](sparkdemo-optionalpickerconfigurationitemview.md) |
| 0.51 | 2 | [SparkCheckboxGroup](sparkcomponentselectioncontrols-sparkcheckboxgroup.md), [SparkRadioGroup](sparkcomponentselectioncontrols-sparkradiogroup.md) |
| 0.51 | 1 | [ListBody](../ant-design-ant-design/antd-listbody.md) |
| 0.51 | 1 | [AdaptativeStackIllustrationView](sparkdemo-adaptativestackillustrationview.md) |
| 0.51 | 1 | [RatingDisplay.Stars](../leboncoin-spark-web/spark-ui-components-ratingdisplay-stars.md) |
| 0.51 | 1 | [Tabs.List](../leboncoin-spark-web/spark-ui-components-tabs-list.md) |
| 0.52 | 1 | [ProgressTrackerView](sparkcomponentprogresstracker-progresstrackerview.md) |
| 0.52 | 1 | [ProgressBarView](sparkcomponentprogressbar-progressbarview.md) |
| 0.52 | 1 | [TagView](sparkcomponenttag-tagview.md) |
| 0.52 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-multiple-elements-home.md) |
| 0.52 | 1 | [Combobox.Input](../leboncoin-spark-web/spark-ui-components-combobox-input.md) |
| 0.52 | 1 | [Textarea](../leboncoin-spark-web/spark-ui-components-textarea.md) |
| 0.52 | 1 | [Skeleton.Line](../leboncoin-spark-web/spark-ui-components-skeleton-line.md) |
| 0.52 | 1 | [FixedWidgets](../ng-zorro-ng-zorro-antd/ng-zorro-antd-fixedwidgets.md) |
| 0.52 | 1 | [ToggleConfigurationItemView](sparkdemo-toggleconfigurationitemview.md) |
| 0.52 | 1 | [NzCronExpressionPreview](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.52 | 1 | [SnackbarView](sparkcomponentsnackbar-snackbarview.md) |
| 0.52 | 1 | [QuantityStepper](../acme-ios/acmeui-quantitystepper.md) |
| 0.53 | 1 | [TagList](../acme-design-system/acmetag-taglist.md) |
| 0.53 | 1 | [FileUploadPreviewFileViewer](sparkcomponentfileupload-fileuploadpreviewfileviewer.md) |
| 0.53 | 1 | [SparkTab](sparkcomponenttab-sparktab.md) |
| 0.53 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-tabs-tabs-with-pure-tailwind-home.md) |
| 0.53 | 1 | [TextFieldCommonContentSideConfigurationView](sparkdemo-textfieldcommoncontentsideconfigurationview.md) |
| 0.53 | 1 | [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) |
| 0.53 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-page-page.md) |
| 0.53 | 1 | [CheckboxStates](../leboncoin-spark-android/spark-checkboxstates.md) |
| 0.53 | 1 | [ModalSample](../leboncoin-spark-android/spark-catalog-modalsample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/InputOTP/Sources/Core/View/Public/SparkInputOTP.swift`
- Read on 2026-12-02
- Fingerprint `9cade997d9d6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
