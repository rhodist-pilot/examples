---
component: leboncoin/spark-ios#Modules/Components/RadioButton/Sources/Core/View/SwiftUI/RadioButtonGroupView.swift:RadioButtonGroupView
name: RadioButtonGroupView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 63.89
dimensions:
  accessibility: null
  api-design: 0.8055
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.5
  i18n: 0
  performance: 1
  resilience: 0.4167
  security: 1
  testing: 0.54
  token-compliance: 0.365
  versioning: 1
findings: 12
failing:
  - accessibility-tests
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - input-documentation
  - input-naming
  - pluralization
  - spacing-tokens
  - style-overrides
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/RadioButton/Sources/Core/View/SwiftUI/RadioButtonView.swift:RadioButtonView
  - leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/Deprecated/SwiftUI/TabView.swift:TabView
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/Addons/View/SwiftUI/Deprecated/TextFieldAddons.swift:TextFieldAddons
  - leboncoin/spark-ios#Modules/Components/Switch/Sources/Core/View/SwiftUI/SwitchView.swift:SwitchView
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/SwiftUI/ProgressTrackerView.swift:ProgressTrackerView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: fd3414f38f61
---

# RadioButtonGroupView

[← all components](../../README.md) · 63.9 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title RadioButtonGroupView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["RadioButtonGroupView"]{0.365, 0.805, 0.500, 0.540, 1.000, 1.000, 1.000, 0.000, 0.417, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 2 of 4 | 37%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 81% |
| Documentation | 0.10 | 70% | 4 of 6 | 50%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 54%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 42%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: groupLayout, intent, items, labelAlignment, radioButtonLabelPosition, selectedID, state, theme, title. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: selectedID (ref). |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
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

3 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
VStack                     2 styles, 1 hardcoded
├─ radioButtonItems        when groupLayout is 'vertical'
└─ horizontalRadioButtons  when groupLayout is not 'vertical'
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **VStack** — 1 hardcoded style value that could come from design tokens.
- (~) **radioButtonItems** — Rhodist could not tell what kind of element \<radioButtonItems> is.
- (~) **horizontalRadioButtons** — Rhodist could not tell what kind of element \<horizontalRadioButtons> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title RadioButtonGroupView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RadioButtonGroupView: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioButtonView: [0.82, 0.90]
    TabView: [0.57, 0.73]
    TextFieldAddons: [0.56, 0.59]
    SwitchView: [0.51, 0.67]
    ProgressTrackerView: [0.33, 0.67]
    SparkFileUploadButton: [0.27, 0.82]
    SparkTabItemRenderer: [0.14, 0.70]
    SparkTab: [0.08, 0.78]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) |
| 0.32 | 1 | [TabView](sparkcomponenttab-tabview.md) |
| 0.32 | 1 | [TextFieldAddons](sparkcomponenttextinput-textfieldaddons.md) |
| 0.32 | 1 | [SwitchView](sparkcomponentswitch-switchview.md) |
| 0.34 | 1 | [ProgressTrackerView](sparkcomponentprogresstracker-progresstrackerview.md) |
| 0.34 | 1 | [SparkFileUploadButton](sparkcomponentfileupload-sparkfileuploadbutton.md) |
| 0.35 | 1 | [SparkTabItemRenderer](sparkcomponenttab-sparktabitemrenderer.md) |
| 0.35 | 1 | [SparkTab](sparkcomponenttab-sparktab.md) |
| 0.35 | 1 | [ProgressBarView](sparkcomponentprogressbar-progressbarview.md) |
| 0.36 | 2 | [ProgressTrackerHorizontalView](sparkcomponentprogresstracker-progresstrackerhorizontalview.md), [ProgressTrackerVerticalView](sparkcomponentprogresstracker-progresstrackerverticalview.md) |
| 0.36 | 1 | [EnumConfigurationItemView](sparkdemo-enumconfigurationitemview.md) |
| 0.36 | 1 | [OptionalEnumConfigurationItemView](sparkdemo-optionalenumconfigurationitemview.md) |
| 0.37 | 1 | [DynamicTypeConfigurationItemView](sparkdemo-dynamictypeconfigurationitemview.md) |
| 0.38 | 1 | [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md) |
| 0.38 | 1 | [PopoverViewDeprecated](sparkcomponentpopover-popoverviewdeprecated.md) |
| 0.38 | 1 | [ThemeConfigurationItemView](sparkdemo-themeconfigurationitemview.md) |
| 0.38 | 1 | [SparkSegmentedControlItemRenderer](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemrenderer.md) |
| 0.38 | 1 | [TextFieldView](sparkcomponenttextinput-textfieldview.md) |
| 0.38 | 1 | [SpinnerView](sparkcomponentspinner-spinnerview.md) |
| 0.39 | 1 | [TagView](sparkcomponenttag-tagview.md) |
| 0.39 | 2 | [SparkSegmentedControlItemAccessibilityRenderer](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemaccessibilityrenderer.md), [SparkTabItemAccessibilityRenderer](sparkcomponenttab-sparktabitemaccessibilityrenderer.md) |
| 0.40 | 2 | [ConfigurationItemView](sparkdemo-configurationitemview.md), [ItemConfigurationView](sparkdemo-itemconfigurationview.md) |
| 0.40 | 1 | [SparkSpinner](sparkcomponentspinner-sparkspinner.md) |
| 0.40 | 1 | [SnackbarView](sparkcomponentsnackbar-snackbarview.md) |
| 0.40 | 1 | [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md) |
| 0.41 | 1 | [SparkAdaptiveStack](sparkcommon-sparkadaptivestack.md) |
| 0.41 | 1 | [ConfiguredBottomSheet](../leboncoin-spark-android/spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-configuredbottomsheet.md) |
| 0.41 | 1 | [ComponentViewable](sparkdemo-componentviewable.md) |
| 0.41 | 1 | [ProgressBarContentViewDeprecated](sparkcomponentprogressbar-progressbarcontentviewdeprecated.md) |
| 0.41 | 1 | [SparkDivider](sparkcomponentdivider-sparkdivider.md) |
| 0.41 | 2 | [SparkOptionalHStack](sparkcommon-sparkoptionalhstack.md), [SparkOptionalVStack](sparkcommon-sparkoptionalvstack.md) |
| 0.41 | 1 | [ComponentDisplayView](sparkdemo-componentdisplayview.md) |
| 0.41 | 2 | [InputGroup.LeadingAddon](../leboncoin-spark-web/spark-ui-components-inputgroup-leadingaddon.md), [InputGroup.TrailingAddon](../leboncoin-spark-web/spark-ui-components-inputgroup-trailingaddon.md) |
| 0.41 | 1 | [SparkSegmentedGauge](sparkcomponentsegmentedgauge-sparksegmentedgauge.md) |
| 0.41 | 1 | [Tag](../acme-design-system/acmetag-tag.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/RadioButton/Sources/Core/View/SwiftUI/RadioButtonGroupView.swift`
- Read on 2026-12-02
- Fingerprint `fd3414f38f61`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
