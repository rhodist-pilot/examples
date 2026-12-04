---
component: leboncoin/spark-ios#Modules/Components/Snackbar/Sources/Core/View/UIKit/SparkUISnackbar.swift:SparkUISnackbar
name: SparkUISnackbar
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 76.17
dimensions:
  accessibility: 0
  api-design: 0.8444
  code-quality: 0.9892
  composition: 1
  dependencies: 1
  documentation: 0.7857
  i18n: 1
  performance: 1
  resilience: 0.3333
  security: 1
  testing: 0.5
  token-compliance: 1
  versioning: 1
findings: 6
failing:
  - accessibility-tests
  - edge-case-coverage
  - image-name
  - input-defaults
  - null-tolerance
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/UIKit/SparkUITag.swift:SparkUITag
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/SparkUIBadge.swift:SparkUIBadge
  - leboncoin/spark-ios#Modules/Components/SegmentedGauge/Sources/Core/View/UIKit/SparkUISegmentedGauge.swift:SparkUISegmentedGauge
  - NG-ZORRO/ng-zorro-antd#components/cron-expression/cron-expression-label.component.ts:NzCronExpressionLabel
  - leboncoin/spark-ios#Modules/Components/Switch/Sources/Core/View/UIKit/SwitchUIView.swift:SwitchUIView
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: aec669388d59
---

# SparkUISnackbar

[← all components](../../README.md) · 76.2 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkUISnackbar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUISnackbar"]{0.000, 1.000, 0.844, 0.786, 0.500, 1.000, 0.989, 1.000, 1.000, 0.333, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 0 of 1 | 0%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 84% |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 99% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Input defaults | API Design | 22% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 6 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## What it renders

8 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView          identifier="(dynamic)"
├─ UIStackView
├─ UIStackView
├─ UIStackView
├─ UIView
├─ UIImageView
├─ UILabel
└─ UILabel
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkUISnackbar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkUISnackbar: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUITag: [0.82, 0.26]
    SparkUIBadge: [0.75, 0.74]
    SparkUISegmentedGauge: [0.61, 0.50]
    NzCronExpressionLabel: [0.30, 0.50]
    SwitchUIView: [0.24, 0.10]
    SparkUIRatingDisplay +1 tied: [0.15, 0.44]
    SparkUIDivider: [0.12, 0.62]
    ColorIndicator: [0.08, 0.21]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [SparkUITag](spark-sparkuitag.md) |
| 0.16 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.18 | 1 | [SparkUISegmentedGauge](spark-sparkuisegmentedgauge.md) |
| 0.22 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.22 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.23 | 2 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md), [SparkUIXXX](spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.24 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.24 | 1 | [ColorIndicator](../tusen-ai-naive-ui/naive-ui-colorindicator.md) |
| 0.25 | 1 | [ContentView](spark-contentview.md) |
| 0.25 | 1 | [Col](../ant-design-ant-design/antd-col.md) |
| 0.26 | 1 | [Space.Compact](../ant-design-ant-design/antd-space-compact.md) |
| 0.26 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.26 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.26 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.26 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.27 | 1 | [Row](../tusen-ai-naive-ui/naive-ui-row.md) |
| 0.27 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.27 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.27 | 1 | [Card.Grid](../ant-design-ant-design/antd-card-grid.md) |
| 0.27 | 1 | [RatingStarUIView](spark-ratingstaruiview.md) |
| 0.28 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.28 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.28 | 1 | [Badge.Ribbon](../ant-design-ant-design/antd-badge-ribbon.md) |
| 0.28 | 1 | [ButtonUIImageView](spark-buttonuiimageview.md) |
| 0.28 | 1 | [Result](../tusen-ai-naive-ui/naive-ui-result.md) |
| 0.28 | 1 | [ButtonGroupLayout](../leboncoin-spark-android/spark-catalog-buttongrouplayout.md) |
| 0.28 | 1 | [FormFieldUIView](spark-formfielduiview.md) |
| 0.28 | 1 | [Carousel](../ant-design-ant-design/antd-carousel.md) |
| 0.29 | 1 | [InputOTPSlot](sparkcomponentinputotp-inputotpslot.md) |
| 0.29 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.29 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.29 | 2 | [SwitchOff](../huntabyte-bits-ui/docs-switchoff.md), [SwitchOn](../huntabyte-bits-ui/docs-switchon.md) |
| 0.29 | 1 | [ButtonUIView](spark-buttonuiview.md) |
| 0.29 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.29 | 1 | [Field](../acme-design-system/fixture-feature-react-composition-field.md) |
| 0.29 | 1 | [BadgedBoxIntentPreview](../leboncoin-spark-android/spark-badgedboxintentpreview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Snackbar/Sources/Core/View/UIKit/SparkUISnackbar.swift`
- Read on 2026-12-04
- Fingerprint `aec669388d59`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
