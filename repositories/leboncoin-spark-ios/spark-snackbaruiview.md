---
component: leboncoin/spark-ios#Modules/Components/Snackbar/Sources/Core/View/Deprecated/UIKit/SnackbarUIView.swift:SnackbarUIView
name: SnackbarUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 58.93
dimensions:
  accessibility: 0
  api-design: 0.7928
  code-quality: 0.9244
  composition: 1
  dependencies: 1
  documentation: 0.449
  i18n: 1
  performance: 1
  resilience: 0.75
  security: 1
  testing: 0.5
  token-compliance: 0.1
  versioning: 1
findings: 12
failing:
  - accessibility-tests
  - border-tokens
  - color-tokens
  - component-description
  - edge-case-coverage
  - image-name
  - input-defaults
  - input-documentation
  - spacing-tokens
  - theme-compatibility
  - typography-tokens
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/Deprecated/BadgeUIView.swift:BadgeUIView
  - leboncoin/spark-ios#Modules/Components/Icon/Sources/Core/View/Deprecated/IconUIView.swift:IconUIView
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/component/Component.kt:EmptyExamplesState
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/UIKit/SparkUITag.swift:SparkUITag
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/BadgedBox.kt:BadgedBoxIntentPreview
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 2b0450f19013
---

# SnackbarUIView

[← all components](../../README.md) · 58.9 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SnackbarUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SnackbarUIView"]{0.000, 0.100, 0.793, 0.449, 0.500, 1.000, 0.924, 1.000, 1.000, 0.750, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 0 of 1 | 0%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 6 | 10%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 79% |
| Documentation | 0.10 | 70% | 3 of 6 | 45%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 75% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Input defaults | API Design | 25% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 57% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: imageView, label, buttonView. |

## What it renders

8 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView             identifier="(dynamic)"  ·  2 styles, 2 hardcoded
├─ UIStackView     1 styles, 1 hardcoded
│  └─ UIStackView  3 styles, 3 hardcoded
├─ UIView
├─ UIView
│  └─ UIImageView  1 styles, 1 hardcoded
└─ UIView
   └─ UILabel      identifier="(dynamic)"  ·  3 styles, 3 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UIView** — 2 hardcoded style values that could come from design tokens.
- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.
- (~) **UIStackView** — 3 hardcoded style values that could come from design tokens.
- (~) **UIImageView** — 1 hardcoded style value that could come from design tokens.
- (~) **UILabel** — 3 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SnackbarUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SnackbarUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    BadgeUIView: [0.82, 0.56]
    IconUIView: [0.44, 0.40]
    EmptyExamplesState: [0.34, 0.66]
    SparkUITag: [0.20, 0.62]
    BadgedBoxIntentPreview: [0.14, 0.90]
    WipIllustration: [0.13, 0.60]
    AvatarLetterState: [0.09, 0.86]
    SparkUISnackbar: [0.08, 0.82]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [BadgeUIView](spark-badgeuiview.md) |
| 0.23 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.24 | 1 | [EmptyExamplesState](../leboncoin-spark-android/spark-catalog-emptyexamplesstate.md) |
| 0.25 | 1 | [SparkUITag](spark-sparkuitag.md) |
| 0.26 | 1 | [BadgedBoxIntentPreview](../leboncoin-spark-android/spark-badgedboxintentpreview.md) |
| 0.26 | 1 | [WipIllustration](../leboncoin-spark-android/spark-catalog-wipillustration.md) |
| 0.26 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.26 | 1 | [SparkUISnackbar](spark-sparkuisnackbar.md) |
| 0.26 | 1 | [DimItemView](sparkdemo-dimitemview.md) |
| 0.26 | 1 | [LayoutSpacingItemView](sparkdemo-layoutspacingitemview.md) |
| 0.27 | 1 | [BorderItemView](sparkdemo-borderitemview.md) |
| 0.27 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.27 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.27 | 1 | [CircularSmall](../leboncoin-spark-android/spark-circularsmall.md) |
| 0.27 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.27 | 1 | [TypographyItemView](sparkdemo-typographyitemview.md) |
| 0.27 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.27 | 1 | [DropShadowItemView](sparkdemo-dropshadowitemview.md) |
| 0.28 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.28 | 1 | [PreviewFileTexts](../leboncoin-spark-android/spark-previewfiletexts.md) |
| 0.28 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.28 | 1 | [SparkUISegmentedGauge](spark-sparkuisegmentedgauge.md) |
| 0.28 | 1 | [PriceTag](../acme-design-system/installed-pods-sources-storefront-pricetag.md) |
| 0.28 | 1 | [ProgressTrackerIndicatorView](sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.28 | 1 | [SparkBadge](../leboncoin-spark-android/spark-sparkbadge.md) |
| 0.28 | 1 | [RatingDisplayUIView](spark-ratingdisplayuiview.md) |
| 0.28 | 1 | [ColorItemView](sparkdemo-coloritemview.md) |
| 0.29 | 1 | [CompanyAvatarPlaceholder](../leboncoin-spark-android/spark-companyavatarplaceholder.md) |
| 0.29 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.29 | 2 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md), [SparkUIXXX](spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.29 | 2 | [ShapeItem · spark-catalog](../leboncoin-spark-android/spark-catalog-shapeitem.md), [ShapeItem · spark-core](../leboncoin-spark-android/spark-core-shapeitem.md) |
| 0.30 | 1 | [Indicator](../leboncoin-spark-android/spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.30 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.30 | 1 | [CartBadge](../acme-storefront/acme-storefront-cartbadge.md) |
| 0.30 | 1 | [DragHandle](../leboncoin-spark-android/spark-draghandle.md) |
| 0.30 | 1 | [ProgressTrackerTrackUIView](spark-progresstrackertrackuiview.md) |
| 0.30 | 1 | [SparkNavigationBar](../leboncoin-spark-android/spark-sparknavigationbar.md) |
| 0.30 | 1 | [SegmentedGaugeSegmentUIView](spark-segmentedgaugesegmentuiview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Snackbar/Sources/Core/View/Deprecated/UIKit/SnackbarUIView.swift`
- Read on 2026-12-04
- Fingerprint `2b0450f19013`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
