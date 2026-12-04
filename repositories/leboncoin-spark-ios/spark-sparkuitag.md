---
component: leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/UIKit/SparkUITag.swift:SparkUITag
name: SparkUITag
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 65.32
dimensions:
  accessibility: 0
  api-design: 0.8889
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.7857
  i18n: 1
  performance: 1
  resilience: 0.4444
  security: 1
  testing: 0.5
  token-compliance: 0.2743
  versioning: 1
findings: 8
failing:
  - accessibility-tests
  - edge-case-coverage
  - image-name
  - input-defaults
  - null-tolerance
  - spacing-tokens
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/SegmentedGauge/Sources/Core/View/UIKit/SparkUISegmentedGauge.swift:SparkUISegmentedGauge
  - leboncoin/spark-ios#Modules/Components/Snackbar/Sources/Core/View/UIKit/SparkUISnackbar.swift:SparkUISnackbar
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/SparkUIBadge.swift:SparkUIBadge
  - leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Display/View/UIKit/SparkUIRatingDisplay.swift:SparkUIRatingDisplay
  - leboncoin/spark-ios#.claude/skills/spark-component-view/template/UIKit/SparkUIXXX.swift:SparkUIXXX
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 91ab781d5e6f
---

# SparkUITag

[← all components](../../README.md) · 65.3 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkUITag
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUITag"]{0.000, 0.274, 0.889, 0.786, 0.500, 1.000, 1.000, 1.000, 1.000, 0.444, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 0 of 1 | 0%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 27%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 89% |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 44%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Input defaults | API Design | 44% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 44% | Every optional input can be left out without breaking the component. | Add defensive access for the 5 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## What it renders

4 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView          accessibilityElement="true"
├─ UIStackView  1 styles, 1 hardcoded
├─ UIImageView
└─ UILabel
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkUITag
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkUITag: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUISegmentedGauge: [0.82, 0.70]
    SparkUISnackbar: [0.65, 0.70]
    SparkUIBadge: [0.50, 0.90]
    SparkUIRatingDisplay +1 tied: [0.31, 0.65]
    IconUIView: [0.24, 0.28]
    NzCronExpressionLabel: [0.16, 0.71]
    ButtonGroupLayout: [0.12, 0.29]
    SnackbarUIView: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [SparkUISegmentedGauge](spark-sparkuisegmentedgauge.md) |
| 0.15 | 1 | [SparkUISnackbar](spark-sparkuisnackbar.md) |
| 0.18 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.21 | 2 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md), [SparkUIXXX](spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.22 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.24 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.25 | 1 | [ButtonGroupLayout](../leboncoin-spark-android/spark-catalog-buttongrouplayout.md) |
| 0.25 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.25 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.25 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.26 | 1 | [DevModeView](sparkdemo-devmodeview.md) |
| 0.26 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.26 | 1 | [BadgedBoxIntentPreview](../leboncoin-spark-android/spark-badgedboxintentpreview.md) |
| 0.27 | 1 | [ColorIndicator](../tusen-ai-naive-ui/naive-ui-colorindicator.md) |
| 0.27 | 1 | [FormFieldUIView](spark-formfielduiview.md) |
| 0.27 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.27 | 1 | [ContentView](spark-contentview.md) |
| 0.27 | 1 | [EnergyRatingExample](../leboncoin-spark-android/spark-catalog-energyratingexample.md) |
| 0.28 | 1 | [FilterExample](../leboncoin-spark-android/spark-catalog-filterexample.md) |
| 0.28 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.28 | 1 | [MultiRowExample](../leboncoin-spark-android/spark-catalog-multirowexample.md) |
| 0.28 | 1 | [Col](../ant-design-ant-design/antd-col.md) |
| 0.28 | 1 | [CheckboxCardStates](../leboncoin-spark-android/spark-checkboxcardstates.md) |
| 0.28 | 1 | [Space.Compact](../ant-design-ant-design/antd-space-compact.md) |
| 0.28 | 1 | [SparkSegmentedGauge](../leboncoin-spark-android/spark-sparksegmentedgauge.md) |
| 0.28 | 1 | [RatingDisplayUIView](spark-ratingdisplayuiview.md) |
| 0.28 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.28 | 1 | [WipIllustration](../leboncoin-spark-android/spark-catalog-wipillustration.md) |
| 0.28 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.28 | 1 | [RatingSimpleSample](../leboncoin-spark-android/spark-catalog-ratingsimplesample.md) |
| 0.28 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.28 | 1 | [SingleRowExample](../leboncoin-spark-android/spark-catalog-singlerowexample.md) |
| 0.28 | 1 | [CatalogTabBar](../leboncoin-spark-android/spark-catalog-catalogtabbar.md) |
| 0.29 | 1 | [RatingStarUIView](spark-ratingstaruiview.md) |
| 0.29 | 1 | [SparkUIChip](spark-sparkuichip.md) |
| 0.29 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.29 | 1 | [ButtonUIImageView](spark-buttonuiimageview.md) |
| 0.29 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Tag/Sources/Core/View/UIKit/SparkUITag.swift`
- Read on 2026-12-04
- Fingerprint `91ab781d5e6f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
