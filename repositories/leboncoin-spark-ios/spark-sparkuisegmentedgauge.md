---
component: leboncoin/spark-ios#Modules/Components/SegmentedGauge/Sources/Core/View/UIKit/SparkUISegmentedGauge.swift:SparkUISegmentedGauge
name: SparkUISegmentedGauge
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 76.05
dimensions:
  accessibility: null
  api-design: 0.8509
  code-quality: 0.9875
  composition: 1
  dependencies: 1
  documentation: 0.7857
  i18n: 1
  performance: 1
  resilience: 0.4545
  security: 1
  testing: 0.8
  token-compliance: 0.2514
  versioning: 1
findings: 6
failing:
  - edge-case-coverage
  - input-defaults
  - null-tolerance
  - spacing-tokens
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/UIKit/SparkUITag.swift:SparkUITag
  - leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Display/View/UIKit/SparkUIRatingDisplay.swift:SparkUIRatingDisplay
  - leboncoin/spark-ios#.claude/skills/spark-component-view/template/UIKit/SparkUIXXX.swift:SparkUIXXX
  - leboncoin/spark-ios#Modules/Components/Snackbar/Sources/Core/View/UIKit/SparkUISnackbar.swift:SparkUISnackbar
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/SparkUIBadge.swift:SparkUIBadge
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 6a1a13420d56
---

# SparkUISegmentedGauge

[← all components](../../README.md) · 76.0 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkUISegmentedGauge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkUISegmentedGauge"]{0.251, 0.851, 0.786, 0.800, 1.000, 0.988, 1.000, 1.000, 0.455, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 25%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 85% |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 3 of 4 | 80% |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 99% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 45%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Input defaults | API Design | 45% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 45% | Every optional input can be left out without breaking the component. | Add defensive access for the 6 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## What it renders

5 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView          identifier="(dynamic)"  ·  accessibilityElement="true"  ·  1 styles, 1 hardcoded
├─ UIStackView  1 styles, 1 hardcoded
├─ UILabel
├─ UIStackView  1 styles, 1 hardcoded
└─ UILabel
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UIView** — 1 hardcoded style value that could come from design tokens.
- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.
- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkUISegmentedGauge
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkUISegmentedGauge: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUITag: [0.82, 0.31]
    SparkUIRatingDisplay +1 tied: [0.62, 0.45]
    SparkUISnackbar: [0.54, 0.50]
    SparkUIBadge: [0.51, 0.69]
    NzCronExpressionLabel: [0.16, 0.50]
    ButtonGroupLayout: [0.11, 0.11]
    FormFieldUIView: [0.08, 0.29]
    IconUIView: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [SparkUITag](spark-sparkuitag.md) |
| 0.16 | 2 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md), [SparkUIXXX](spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.18 | 1 | [SparkUISnackbar](spark-sparkuisnackbar.md) |
| 0.18 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.25 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.26 | 1 | [ButtonGroupLayout](../leboncoin-spark-android/spark-catalog-buttongrouplayout.md) |
| 0.27 | 1 | [FormFieldUIView](spark-formfielduiview.md) |
| 0.27 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.27 | 1 | [Space.Compact](../ant-design-ant-design/antd-space-compact.md) |
| 0.27 | 1 | [RatingDisplayUIView](spark-ratingdisplayuiview.md) |
| 0.28 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.28 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.28 | 1 | [SparkSegmentedGauge](../leboncoin-spark-android/spark-sparksegmentedgauge.md) |
| 0.28 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.28 | 1 | [Col](../ant-design-ant-design/antd-col.md) |
| 0.28 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.28 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.28 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.29 | 1 | [ColorIndicator](../tusen-ai-naive-ui/naive-ui-colorindicator.md) |
| 0.29 | 1 | [Row](../tusen-ai-naive-ui/naive-ui-row.md) |
| 0.29 | 1 | [DevModeView](sparkdemo-devmodeview.md) |
| 0.29 | 1 | [Card.Grid](../ant-design-ant-design/antd-card-grid.md) |
| 0.29 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.30 | 1 | [SparkAdaptiveUIStackView](spark-sparkadaptiveuistackview.md) |
| 0.30 | 1 | [ButtonUIView](spark-buttonuiview.md) |
| 0.30 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.30 | 1 | [CheckboxCardStates](../leboncoin-spark-android/spark-checkboxcardstates.md) |
| 0.30 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.30 | 1 | [Carousel](../ant-design-ant-design/antd-carousel.md) |
| 0.30 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.30 | 1 | [EnergyRatingExample](../leboncoin-spark-android/spark-catalog-energyratingexample.md) |
| 0.30 | 1 | [ContentView](spark-contentview.md) |
| 0.30 | 1 | [CatalogTabBar](../leboncoin-spark-android/spark-catalog-catalogtabbar.md) |
| 0.30 | 2 | [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.30 | 1 | [MultiRowExample](../leboncoin-spark-android/spark-catalog-multirowexample.md) |
| 0.30 | 1 | [Step](../tusen-ai-naive-ui/naive-ui-step.md) |
| 0.30 | 1 | [FilterExample](../leboncoin-spark-android/spark-catalog-filterexample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/SegmentedGauge/Sources/Core/View/UIKit/SparkUISegmentedGauge.swift`
- Read on 2026-12-04
- Fingerprint `6a1a13420d56`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
