---
component: leboncoin/spark-ios#.claude/skills/spark-component-view/template/UIKit/SparkUIXXX.swift:SparkUIXXX
name: SparkUIXXX
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 73.01
dimensions:
  accessibility: null
  api-design: 0.7662
  code-quality: 0.9167
  composition: 1
  dependencies: 1
  documentation: 0.7653
  i18n: 1
  performance: 1
  resilience: 0.2308
  security: 1
  testing: 0.92
  token-compliance: 0.1673
  versioning: 1
findings: 8
failing:
  - color-tokens
  - few-inputs
  - few-todos
  - input-defaults
  - null-tolerance
  - spacing-tokens
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Display/View/UIKit/SparkUIRatingDisplay.swift:SparkUIRatingDisplay
  - leboncoin/spark-ios#Modules/Components/SegmentedGauge/Sources/Core/View/UIKit/SparkUISegmentedGauge.swift:SparkUISegmentedGauge
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/UIKit/SparkUITag.swift:SparkUITag
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/SparkUIBadge.swift:SparkUIBadge
  - leboncoin/spark-ios#Modules/Components/Snackbar/Sources/Core/View/UIKit/SparkUISnackbar.swift:SparkUISnackbar
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: a7463db7f969
---

# SparkUIXXX

[← all components](../../README.md) · 73.0 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkUIXXX
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkUIXXX"]{0.167, 0.766, 0.765, 0.920, 1.000, 0.917, 1.000, 1.000, 0.231, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 4 | 17%, below threshold |
| API Design | 0.10 | 70% | 2 of 4 | 77% |
| Documentation | 0.10 | 70% | 5 of 6 | 77% |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 23%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Deferred work | Code Quality | 0% | The component's source records little deferred work in comments. | Resolve or file issues for the 10 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Input defaults | API Design | 23% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 23% | Every optional input can be left out without breaking the component. | Add defensive access for the 10 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## What it renders

5 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView          accessibilityElement="true"  ·  identifier="(dynamic)"  ·  value="(dynamic)"  ·  1 styles, 1 hardcoded
├─ UIStackView  1 styles, 1 hardcoded
├─ UILabel
├─ UILabel
└─ UILabel
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UIView** — 1 hardcoded style value that could come from design tokens.
- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md) | identical |

## How it compares

```mermaid
quadrantChart
    title SparkUIXXX
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkUIXXX +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUISegmentedGauge: [0.82, 0.56]
    SparkUITag: [0.51, 0.34]
    SparkUIBadge: [0.42, 0.78]
    SparkUISnackbar: [0.37, 0.57]
    IconUIView: [0.16, 0.10]
    ProgressBarContainerUIView: [0.12, 0.62]
    SparkUISpinner: [0.10, 0.46]
    SwitchUIView: [0.08, 0.20]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md) |
| 0.16 | 1 | [SparkUISegmentedGauge](spark-sparkuisegmentedgauge.md) |
| 0.21 | 1 | [SparkUITag](spark-sparkuitag.md) |
| 0.23 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.23 | 1 | [SparkUISnackbar](spark-sparkuisnackbar.md) |
| 0.27 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.28 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.28 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.28 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.29 | 1 | [BadgeUIView](spark-badgeuiview.md) |
| 0.29 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.29 | 1 | [RatingDisplayUIView](spark-ratingdisplayuiview.md) |
| 0.29 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.30 | 1 | [FormFieldUIView](spark-formfielduiview.md) |
| 0.30 | 1 | [ButtonUIView](spark-buttonuiview.md) |
| 0.31 | 1 | [PriceTag](../acme-design-system/installed-pods-sources-storefront-pricetag.md) |
| 0.31 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.32 | 1 | [ButtonGroupLayout](../leboncoin-spark-android/spark-catalog-buttongrouplayout.md) |
| 0.32 | 1 | [SparkAdaptiveUIStackView](spark-sparkadaptiveuistackview.md) |
| 0.32 | 1 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-gauge-segmentedgauge-1b7266ed-indicator.md) |
| 0.32 | 1 | [TextLinkUIView](spark-textlinkuiview.md) |
| 0.32 | 1 | [DragHandle](../leboncoin-spark-android/spark-draghandle.md) |
| 0.32 | 1 | [CircularSmall](../leboncoin-spark-android/spark-circularsmall.md) |
| 0.33 | 1 | [Space.Compact](../ant-design-ant-design/antd-space-compact.md) |
| 0.33 | 1 | [Carousel](../ant-design-ant-design/antd-carousel.md) |
| 0.33 | 1 | [StepperFormScaffold](../leboncoin-spark-android/spark-stepperformscaffold.md) |
| 0.33 | 1 | [Col](../ant-design-ant-design/antd-col.md) |
| 0.33 | 1 | [NIconWrapper](../tusen-ai-naive-ui/naive-ui-niconwrapper.md) |
| 0.33 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.33 | 1 | [SparkNavigationBar](../leboncoin-spark-android/spark-sparknavigationbar.md) |
| 0.33 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.33 | 1 | [ConfiguredHighlightedCard](../leboncoin-spark-android/spark-catalog-configuredhighlightedcard.md) |
| 0.33 | 1 | [Cell](../leboncoin-spark-android/spark-cell.md) |
| 0.33 | 1 | [StarUIView](spark-staruiview.md) |
| 0.33 | 1 | [SparkSegmentedGauge](../leboncoin-spark-android/spark-sparksegmentedgauge.md) |
| 0.33 | 1 | [SparkBadge](../leboncoin-spark-android/spark-sparkbadge.md) |
| 0.33 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |
| 0.33 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.34 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `.claude/skills/spark-component-view/template/UIKit/SparkUIXXX.swift`
- Read on 2026-12-04
- Fingerprint `a7463db7f969`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
