---
component: leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Deprecated/View/UIKit/RatingDisplayUIView.swift:RatingDisplayUIView
name: RatingDisplayUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 74.95
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.7857
  i18n: 0
  performance: 1
  resilience: null
  security: 1
  testing: 0.92
  token-compliance: 0.16
  versioning: 1
findings: 5
failing:
  - border-tokens
  - spacing-tokens
  - text-overflow-handling
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/segmentedcontrol/SegmentedControlDefaults.kt:Indicator
  - leboncoin/spark-ios#Modules/Components/Icon/Sources/Core/View/Deprecated/IconUIView.swift:IconUIView
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/handle/DragHandle.kt:DragHandle
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/UIKit/Container/ProgressBarContainerUIView.swift:ProgressBarContainerUIView
  - leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/SparkUISpinner.swift:SparkUISpinner
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: d8421bbb3d4c
---

# RatingDisplayUIView

[← all components](../../README.md) · 75.0 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title RatingDisplayUIView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["RatingDisplayUIView"]{0.160, 1.000, 0.786, 0.920, 1.000, 1.000, 1.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 4 | 16%, below threshold |
| API Design | 0.10 | 70% | 3 of 3 | 100% |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded border properties with border tokens. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView          identifier="-"  ·  accessibilityElement="true"  ·  value=" / "  ·  5 styles, 5 hardcoded
└─ UIStackView  2 styles, 2 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UIView** — 5 hardcoded style values that could come from design tokens.
- (~) **UIStackView** — 2 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title RatingDisplayUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RatingDisplayUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    Indicator · spark: [0.82, 0.50]
    IconUIView: [0.61, 0.10]
    DragHandle: [0.50, 0.60]
    ProgressBarContainerUIView: [0.26, 0.58]
    SparkUISpinner: [0.23, 0.42]
    BadgeUIView: [0.15, 0.26]
    SpinnerUIView: [0.15, 0.40]
    Indicator · spark: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [Indicator · spark](../leboncoin-spark-android/spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.23 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.24 | 1 | [DragHandle](../leboncoin-spark-android/spark-draghandle.md) |
| 0.25 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.25 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.25 | 1 | [BadgeUIView](spark-badgeuiview.md) |
| 0.25 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.26 | 1 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-gauge-segmentedgauge-1b7266ed-indicator.md) |
| 0.26 | 1 | [SparkBadge](../leboncoin-spark-android/spark-sparkbadge.md) |
| 0.27 | 1 | [Cell](../leboncoin-spark-android/spark-cell.md) |
| 0.27 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.27 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.27 | 1 | [CatalogTabBar](../leboncoin-spark-android/spark-catalog-catalogtabbar.md) |
| 0.27 | 1 | [CheckboxCardStates](../leboncoin-spark-android/spark-checkboxcardstates.md) |
| 0.27 | 1 | [CheckboxControlUIView](spark-checkboxcontroluiview.md) |
| 0.27 | 1 | [SparkUISegmentedGauge](spark-sparkuisegmentedgauge.md) |
| 0.27 | 1 | [SegmentedGaugeSegmentUIView](spark-segmentedgaugesegmentuiview.md) |
| 0.28 | 1 | [SparkUITag](spark-sparkuitag.md) |
| 0.28 | 1 | [DividerSeparatorUIView](spark-dividerseparatoruiview.md) |
| 0.28 | 1 | [StarUIView](spark-staruiview.md) |
| 0.28 | 1 | [Outlined](../leboncoin-spark-android/spark-outlined.md) |
| 0.28 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.29 | 1 | [SparkSegmentedGauge](../leboncoin-spark-android/spark-sparksegmentedgauge.md) |
| 0.29 | 1 | [ShapeSample](../leboncoin-spark-android/spark-catalog-shapesample.md) |
| 0.29 | 2 | [Elevated](../leboncoin-spark-android/spark-elevated.md), [Flat](../leboncoin-spark-android/spark-flat.md) |
| 0.29 | 2 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md), [SparkUIXXX](spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.30 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.30 | 1 | [AspectRatio](../radix-ui-primitives/radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.30 | 1 | [RatingDisplay](../leboncoin-spark-android/spark-ratingdisplay.md) |
| 0.30 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.30 | 1 | [FileUploadPreviewGroupComponentView](sparkdemo-fileuploadpreviewgroupcomponentview.md) |
| 0.30 | 1 | [RatingInputSample](../leboncoin-spark-android/spark-catalog-ratinginputsample.md) |
| 0.30 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.30 | 2 | [LabeledCheckboxGroupExample](../leboncoin-spark-android/spark-catalog-labeledcheckboxgroupexample.md), [LabeledRadioButtonGroupExample](../leboncoin-spark-android/spark-catalog-labeledradiobuttongroupexample.md) |
| 0.30 | 1 | [Col](../ant-design-ant-design/antd-col.md) |
| 0.30 | 1 | [ButtonSample](../leboncoin-spark-android/spark-buttonsample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Rating/Sources/Core/Deprecated/View/UIKit/RatingDisplayUIView.swift`
- Read on 2026-12-04
- Fingerprint `d8421bbb3d4c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
