---
component: leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/SwiftUI/Internal/SparkTabItemRenderer.swift:SparkTabItemRenderer
name: SparkTabItemRenderer
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 88.57
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.5714
  i18n: 1
  performance: 1
  resilience: 1
  security: 1
  testing: 0.88
  token-compliance: 1
  versioning: null
findings: 6
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/SwiftUI/Deprecated/TagView.swift:TagView
  - leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/Deprecated/SpinnerView.swift:SpinnerView
  - leboncoin/spark-ios#Modules/Components/SegmentedControl/Sources/Core/View/Internal/SparkSegmentedControlItemRenderer.swift:SparkSegmentedControlItemRenderer
  - leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/SparkSpinner.swift:SparkSpinner
  - leboncoin/spark-ios#Modules/Components/Popover/Sources/Core/View/SwiftUI/Deprecated/PopoverViewDeprecated.swift:PopoverViewDeprecated
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 78af8368c3de
---

# SparkTabItemRenderer

[← all components](../../README.md) · 88.6 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkTabItemRenderer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkTabItemRenderer"]{1.000, 0.800, 0.571, 0.880, 1.000, 1.000, 1.000, 1.000, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 5 of 5 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 88% |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |

## What it renders

4 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
HStack        10 styles
├─ resizable  when icon is true  ·  1 styles
├─ self       when icon is false  ·  2 styles
└─ self
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **resizable** — Rhodist could not tell what kind of element \<resizable> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SparkTabItem](sparkcomponenttab-sparktabitem.md) | 83.8 |

## How it compares

```mermaid
quadrantChart
    title SparkTabItemRenderer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkTabItemRenderer: [0.93, 0.50] radius: 8, color: #1a7f37
    TagView: [0.82, 0.31]
    SpinnerView: [0.51, 0.31]
    SparkSegmentedControlItemRenderer: [0.42, 0.28]
    SparkSpinner: [0.38, 0.39]
    PopoverViewDeprecated: [0.34, 0.10]
    SparkSegmentedControlItemAccessibilityRenderer +1 tied: [0.28, 0.29]
    Tag: [0.16, 0.19]
    Snackbar: [0.08, 0.34]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [TagView](sparkcomponenttag-tagview.md) |
| 0.24 | 1 | [SpinnerView](sparkcomponentspinner-spinnerview.md) |
| 0.25 | 1 | [SparkSegmentedControlItemRenderer](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemrenderer.md) |
| 0.25 | 1 | [SparkSpinner](sparkcomponentspinner-sparkspinner.md) |
| 0.26 | 1 | [PopoverViewDeprecated](sparkcomponentpopover-popoverviewdeprecated.md) |
| 0.27 | 2 | [SparkSegmentedControlItemAccessibilityRenderer](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemaccessibilityrenderer.md), [SparkTabItemAccessibilityRenderer](sparkcomponenttab-sparktabitemaccessibilityrenderer.md) |
| 0.28 | 1 | [Tag](../acme-design-system/acmetag-tag.md) |
| 0.29 | 1 | [Snackbar](sparkcomponentsnackbar-snackbar.md) |
| 0.29 | 1 | [BadgeView](sparkcomponentbadge-badgeview.md) |
| 0.30 | 1 | [ProgressTrackerIndicatorView](sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.30 | 1 | [ProgressBarContentViewDeprecated](sparkcomponentprogressbar-progressbarcontentviewdeprecated.md) |
| 0.30 | 1 | [TextFieldViewInternal](sparkcomponenttextinput-textfieldviewinternal.md) |
| 0.30 | 1 | [Skeleton.Avatar](../ant-design-ant-design/antd-skeleton-avatar.md) |
| 0.30 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-password-toggle-field-page-page.md) |
| 0.31 | 1 | [SparkSegmentedGauge](sparkcomponentsegmentedgauge-sparksegmentedgauge.md) |
| 0.31 | 1 | [ComponentDisplayView](sparkdemo-componentdisplayview.md) |
| 0.31 | 2 | [ConfigurationItemView](sparkdemo-configurationitemview.md), [ItemConfigurationView](sparkdemo-itemconfigurationview.md) |
| 0.31 | 2 | [LabeledCheckboxGroupExample](../leboncoin-spark-android/spark-catalog-labeledcheckboxgroupexample.md), [LabeledRadioButtonGroupExample](../leboncoin-spark-android/spark-catalog-labeledradiobuttongroupexample.md) |
| 0.31 | 1 | [ScrollAreaViewport](../radix-ui-primitives/radix-ui-react-scroll-area-scrollareaviewport.md) |
| 0.32 | 1 | [FileUploadPreviewGroupComponentView](sparkdemo-fileuploadpreviewgroupcomponentview.md) |
| 0.32 | 2 | [RatingFull](../leboncoin-spark-android/spark-catalog-ratingfull.md), [RatingInputSample](../leboncoin-spark-android/spark-catalog-ratinginputsample.md) |
| 0.32 | 2 | [ButtonSample](../leboncoin-spark-android/spark-buttonsample.md), [RatingsScenario](../leboncoin-spark-android/spark-catalog-ratingsscenario.md) |
| 0.32 | 3 | [CheckboxProvider](../radix-ui-primitives/radix-ui-react-checkbox-checkboxprovider.md), [RadioProvider](../radix-ui-primitives/radix-ui-react-radio-group-radioprovider.md), [SwitchProvider](../radix-ui-primitives/radix-ui-react-switch-switchprovider.md) |
| 0.32 | 2 | [SparkOptionalHStack](sparkcommon-sparkoptionalhstack.md), [SparkOptionalVStack](sparkcommon-sparkoptionalvstack.md) |
| 0.32 | 1 | [PopperContent](../radix-ui-primitives/radix-ui-react-popper-poppercontent.md) |
| 0.32 | 1 | [WaSkeleton](../shoelace-style-webawesome/awesome-me-webawesome-waskeleton.md) |
| 0.32 | 1 | [SparkBadge](sparkcomponentbadge-sparkbadge.md) |
| 0.32 | 1 | [SparkAdaptiveStack](sparkcommon-sparkadaptivestack.md) |
| 0.32 | 4 | [SparkHStack](sparkcommon-sparkhstack.md), [SparkLazyHStack](sparkcommon-sparklazyhstack.md), [SparkLazyVStack](sparkcommon-sparklazyvstack.md), [SparkVStack](sparkcommon-sparkvstack.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Tab/Sources/Core/View/SwiftUI/Internal/SparkTabItemRenderer.swift`
- Read on 2026-12-04
- Fingerprint `78af8368c3de`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
