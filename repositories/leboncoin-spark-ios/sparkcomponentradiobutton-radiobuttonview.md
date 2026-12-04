---
component: leboncoin/spark-ios#Modules/Components/RadioButton/Sources/Core/View/SwiftUI/RadioButtonView.swift:RadioButtonView
name: RadioButtonView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 86.13
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.6429
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.54
  token-compliance: 1
  versioning: 1
findings: 6
failing:
  - accessibility-tests
  - composed-content
  - edge-case-coverage
  - input-documentation
  - input-naming
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/Deprecated/ProgressBarView.swift:ProgressBarView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/TextField/Common/Configuration/TextFieldCommonConfigurationView.swift:TextFieldCommonConfigurationView
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/SwiftUI/ProgressTrackerView.swift:ProgressTrackerView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Main/ConfigurationItemView.swift:ConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Main/ItemConfigurationView.swift:ItemConfigurationView
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 308ce166b05d
---

# RadioButtonView

[← all components](../../README.md) · 86.1 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title RadioButtonView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["RadioButtonView"]{1.000, 0.833, 0.643, 0.540, 1.000, 1.000, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 4 of 6 | 64%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 54%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: selectedID (ref). |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Input documentation | Documentation | 50% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: groupState, intent, labelAlignment, labelPosition. |

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
button  accessibilityValue="(dynamic)"  ·  1 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **button** — Rhodist could not tell what kind of element \<button> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title RadioButtonView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RadioButtonView: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressBarView: [0.82, 0.51]
    TextFieldCommonConfigurationView: [0.41, 0.49]
    ProgressTrackerView: [0.33, 0.27]
    ConfigurationItemView +1 tied: [0.27, 0.50]
    SparkDivider: [0.26, 0.42]
    RadioButtonGroupView: [0.22, 0.10]
    TabSingleItemDeprecated: [0.10, 0.45]
    Snackbar: [0.08, 0.43]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [ProgressBarView](sparkcomponentprogressbar-progressbarview.md) |
| 0.29 | 1 | [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md) |
| 0.29 | 1 | [ProgressTrackerView](sparkcomponentprogresstracker-progresstrackerview.md) |
| 0.30 | 2 | [ConfigurationItemView](sparkdemo-configurationitemview.md), [ItemConfigurationView](sparkdemo-itemconfigurationview.md) |
| 0.30 | 1 | [SparkDivider](sparkcomponentdivider-sparkdivider.md) |
| 0.30 | 1 | [RadioButtonGroupView](sparkcomponentradiobutton-radiobuttongroupview.md) |
| 0.31 | 1 | [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md) |
| 0.31 | 1 | [Snackbar](sparkcomponentsnackbar-snackbar.md) |
| 0.32 | 1 | [TabView](sparkcomponenttab-tabview.md) |
| 0.32 | 1 | [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) |
| 0.33 | 3 | [Layout.Content](../ant-design-ant-design/antd-layout-content.md), [Layout.Footer](../ant-design-ant-design/antd-layout-footer.md), [Layout.Header](../ant-design-ant-design/antd-layout-header.md) |
| 0.33 | 1 | [Slot](../leboncoin-spark-web/spark-ui-components-slot.md) |
| 0.33 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-tabs-tabspopoverabstraction-popover.md) |
| 0.33 | 2 | [Badge](../leboncoin-spark-web/spark-ui-components-badge.md), [Kbd](../leboncoin-spark-web/spark-ui-components-kbd.md) |
| 0.33 | 1 | [WaFormatDate](../shoelace-style-webawesome/awesome-me-webawesome-waformatdate.md) |
| 0.33 | 1 | [SparkTab](sparkcomponenttab-sparktab.md) |
| 0.33 | 1 | [DividerView](sparkcomponentdivider-dividerview.md) |
| 0.34 | 1 | [ComboboxOptions](../tailwindlabs-headlessui/headlessui-react-comboboxoptions.md) |
| 0.34 | 1 | [WaRelativeTime](../shoelace-style-webawesome/awesome-me-webawesome-warelativetime.md) |
| 0.34 | 1 | [TextareaGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-textareagroup-clearbutton.md) |
| 0.34 | 1 | [TabsContent](../radix-ui-primitives/radix-ui-react-tabs-tabscontent.md) |
| 0.34 | 1 | [SliderBubbleInput](../radix-ui-primitives/radix-ui-react-slider-sliderbubbleinput.md) |
| 0.34 | 1 | [FormField.StateMessage](../leboncoin-spark-web/spark-ui-components-formfield-statemessage.md) |
| 0.35 | 1 | [TextLinkView](sparkcomponenttextlink-textlinkview.md) |
| 0.35 | 1 | [SliderThumbProvider](../radix-ui-primitives/radix-ui-react-slider-sliderthumbprovider.md) |
| 0.35 | 1 | [Popover.CloseButton](../leboncoin-spark-web/spark-ui-components-popover-closebutton.md) |
| 0.35 | 10 | [AlertDialog.Overlay](../leboncoin-spark-web/spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](../leboncoin-spark-web/spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](../leboncoin-spark-web/spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](../leboncoin-spark-web/spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](../leboncoin-spark-web/spark-ui-components-dialog-overlay.md), [Dialog.Title](../leboncoin-spark-web/spark-ui-components-dialog-title.md) and 4 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 10. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/RadioButton/Sources/Core/View/SwiftUI/RadioButtonView.swift`
- Read on 2026-12-04
- Fingerprint `308ce166b05d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
