---
component: leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/SparkBadge.swift:SparkBadge
name: SparkBadge
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 78.25
dimensions:
  accessibility: null
  api-design: 0.72
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.775
  i18n: 0
  performance: 1
  resilience: 0.6
  security: 1
  testing: 0.5
  token-compliance: 1
  versioning: 1
findings: 9
failing:
  - accessibility-tests
  - composed-content
  - edge-case-coverage
  - element-access
  - input-defaults
  - input-documentation
  - style-overrides
  - text-overflow-handling
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/Deprecated/BadgeView.swift:BadgeView
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingSmall.kt:SparkRatingSmall
  - leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/SparkSpinner.swift:SparkSpinner
  - leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/Deprecated/SpinnerView.swift:SpinnerView
  - acme/design-system#feature-swiftui-module/Sources/AcmeTag/Tag.swift:Tag
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: f43558c6eaa9
---

# SparkBadge

[← all components](../../README.md) · 78.3 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkBadge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkBadge"]{1.000, 0.720, 0.775, 0.500, 1.000, 1.000, 1.000, 0.000, 0.600, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 3 of 3 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 72% |
| Documentation | 0.10 | 70% | 5 of 7 | 78% |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 60% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Input defaults | API Design | 60% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 60% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: unit, value. |

## What it renders

3 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ZStack               accessibilityIdentifier="(dynamic)"
├─ Text              when text is provided  ·  accessibilityIdentifier="(dynamic)"  ·  3 styles
└─ RoundedRectangle  when text is not provided
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkBadge
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkBadge: [0.93, 0.50] radius: 8, color: #1a7f37
    BadgeView: [0.82, 0.59]
    SparkRatingSmall: [0.61, 0.59]
    SparkSpinner: [0.36, 0.62]
    SpinnerView: [0.26, 0.56]
    Tag: [0.24, 0.47]
    PriceTag: [0.20, 0.10]
    TypographyItemView: [0.10, 0.32]
    SparkRating: [0.08, 0.67]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [BadgeView](sparkcomponentbadge-badgeview.md) |
| 0.27 | 1 | [SparkRatingSmall](../leboncoin-spark-android/spark-sparkratingsmall.md) |
| 0.28 | 1 | [SparkSpinner](sparkcomponentspinner-sparkspinner.md) |
| 0.29 | 1 | [SpinnerView](sparkcomponentspinner-spinnerview.md) |
| 0.29 | 1 | [Tag](../acme-design-system/acmetag-tag.md) |
| 0.29 | 1 | [PriceTag](../acme-design-system/installed-pods-sources-storefront-pricetag.md) |
| 0.30 | 1 | [TypographyItemView](sparkdemo-typographyitemview.md) |
| 0.30 | 1 | [SparkRating](../leboncoin-spark-android/spark-sparkrating.md) |
| 0.31 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.31 | 1 | [TagView](sparkcomponenttag-tagview.md) |
| 0.31 | 1 | [CircularSmall](../leboncoin-spark-android/spark-circularsmall.md) |
| 0.32 | 1 | [LayoutSpacingItemView](sparkdemo-layoutspacingitemview.md) |
| 0.32 | 1 | [Badge · AcmeKit](../acmekit/sources-badge.md) |
| 0.32 | 1 | [BorderItemView](sparkdemo-borderitemview.md) |
| 0.32 | 1 | [Avatar](../acme-design-system/acme-react-avatar.md) |
| 0.32 | 1 | [DimItemView](sparkdemo-dimitemview.md) |
| 0.32 | 1 | [PlaceHolder](../leboncoin-spark-android/spark-placeholder.md) |
| 0.32 | 1 | [SparkTabItemRenderer](sparkcomponenttab-sparktabitemrenderer.md) |
| 0.33 | 2 | [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.33 | 1 | [ProgressTrackerIndicatorView](sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.33 | 1 | [Label](../leboncoin-spark-android/spark-label.md) |
| 0.33 | 1 | [Badge · @acme/react](../acme-design-system/acme-react-badge.md) |
| 0.33 | 1 | [SparkTag](sparkcomponenttag-sparktag.md) |
| 0.34 | 2 | [SwitchOff](../huntabyte-bits-ui/docs-switchoff.md), [SwitchOn](../huntabyte-bits-ui/docs-switchon.md) |
| 0.34 | 1 | [InputOTPSlot](sparkcomponentinputotp-inputotpslot.md) |
| 0.34 | 1 | [WaSkeleton](../shoelace-style-webawesome/awesome-me-webawesome-waskeleton.md) |
| 0.34 | 1 | [DotsIndicatorDot](sparkcomponentdotsindicator-dotsindicatordot.md) |
| 0.34 | 1 | [SparkProgressBarIndeterminate](sparkcomponentprogressbar-sparkprogressbarindeterminate.md) |
| 0.34 | 2 | [SliderDemo](../huntabyte-bits-ui/docs-sliderdemo.md), [SliderDemoVertical](../huntabyte-bits-ui/docs-sliderdemovertical.md) |
| 0.34 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.34 | 1 | [Skeleton.Avatar](../ant-design-ant-design/antd-skeleton-avatar.md) |
| 0.35 | 1 | [TextFieldSideView](sparkdemo-textfieldsideview.md) |
| 0.35 | 1 | [MeterDemo](../huntabyte-bits-ui/docs-meterdemo.md) |
| 0.35 | 1 | [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) |
| 0.35 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.35 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.35 | 1 | [ProgressDemo](../huntabyte-bits-ui/docs-progressdemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Badge/Sources/Core/View/SparkBadge.swift`
- Read on 2026-12-04
- Fingerprint `f43558c6eaa9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
