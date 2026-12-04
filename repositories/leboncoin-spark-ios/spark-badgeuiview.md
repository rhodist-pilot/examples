---
component: leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/Deprecated/BadgeUIView.swift:BadgeUIView
name: BadgeUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 61.98
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9922
  composition: 1
  dependencies: 1
  documentation: 0.5714
  i18n: 0.6
  performance: 1
  resilience: 0
  security: 1
  testing: 0.5
  token-compliance: 0.1169
  versioning: 1
findings: 11
failing:
  - accessibility-tests
  - border-tokens
  - color-tokens
  - component-description
  - edge-case-coverage
  - input-defaults
  - null-tolerance
  - text-overflow-handling
  - theme-compatibility
  - typography-tokens
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Snackbar/Sources/Core/View/Deprecated/UIKit/SnackbarUIView.swift:SnackbarUIView
  - AcmeKit#Sources/Badge.swift:Badge
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/SparkUIBadge.swift:SparkUIBadge
  - acme/design-system#installed-pods/Sources/Storefront/PriceTag.swift:PriceTag
  - leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/Deprecated/SpinnerUIView.swift:SpinnerUIView
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: "092521913939"
---

# BadgeUIView

[← all components](../../README.md) · 62.0 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title BadgeUIView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["BadgeUIView"]{0.117, 0.800, 0.571, 0.500, 1.000, 0.992, 1.000, 0.600, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 5 | 12%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 99% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 60% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView      4 styles, 4 hardcoded
└─ UILabel  identifier="(dynamic)"  ·  text="(dynamic)"  ·  3 styles, 3 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UIView** — 4 hardcoded style values that could come from design tokens.
- (~) **UILabel** — 3 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title BadgeUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    BadgeUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    SnackbarUIView: [0.82, 0.45]
    Badge: [0.69, 0.56]
    SparkUIBadge: [0.25, 0.90]
    PriceTag: [0.15, 0.42]
    SpinnerUIView: [0.14, 0.62]
    RatingDisplayUIView: [0.13, 0.71]
    ProgressBarContainerUIView: [0.11, 0.78]
    SparkUISpinner: [0.08, 0.65]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.22 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.25 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.25 | 1 | [PriceTag](../acme-design-system/installed-pods-sources-storefront-pricetag.md) |
| 0.25 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.25 | 1 | [RatingDisplayUIView](spark-ratingdisplayuiview.md) |
| 0.25 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.26 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.26 | 1 | [StarUIView](spark-staruiview.md) |
| 0.26 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.27 | 1 | [Cell](../leboncoin-spark-android/spark-cell.md) |
| 0.27 | 1 | [TypographyItemView](sparkdemo-typographyitemview.md) |
| 0.27 | 1 | [CircularSmall](../leboncoin-spark-android/spark-circularsmall.md) |
| 0.28 | 1 | [CheckboxControlUIView](spark-checkboxcontroluiview.md) |
| 0.28 | 1 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-gauge-segmentedgauge-1b7266ed-indicator.md) |
| 0.28 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.29 | 2 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md), [SparkUIXXX](spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.29 | 1 | [DragHandle](../leboncoin-spark-android/spark-draghandle.md) |
| 0.29 | 1 | [SparkBadge](../leboncoin-spark-android/spark-sparkbadge.md) |
| 0.29 | 1 | [DropShadowItemView](sparkdemo-dropshadowitemview.md) |
| 0.29 | 1 | [ButtonUIView](spark-buttonuiview.md) |
| 0.29 | 1 | [Indicator · spark](../leboncoin-spark-android/spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.29 | 1 | [BorderItemView](sparkdemo-borderitemview.md) |
| 0.29 | 1 | [DimItemView](sparkdemo-dimitemview.md) |
| 0.29 | 1 | [LayoutSpacingItemView](sparkdemo-layoutspacingitemview.md) |
| 0.30 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.30 | 1 | [CartBadge](../acme-storefront/acme-storefront-cartbadge.md) |
| 0.30 | 1 | [SparkRating](../leboncoin-spark-android/spark-sparkrating.md) |
| 0.30 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.30 | 1 | [SparkUISnackbar](spark-sparkuisnackbar.md) |
| 0.30 | 1 | [ButtonGroupLayout](../leboncoin-spark-android/spark-catalog-buttongrouplayout.md) |
| 0.30 | 1 | [SparkCard](../leboncoin-spark-android/spark-sparkcard.md) |
| 0.30 | 1 | [SparkUITag](spark-sparkuitag.md) |
| 0.30 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.30 | 1 | [CompanyAvatarPlaceholder](../leboncoin-spark-android/spark-companyavatarplaceholder.md) |
| 0.30 | 2 | [ShapeItem · spark-catalog](../leboncoin-spark-android/spark-catalog-shapeitem.md), [ShapeItem · spark-core](../leboncoin-spark-android/spark-core-shapeitem.md) |
| 0.31 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.31 | 1 | [WipIllustration](../leboncoin-spark-android/spark-catalog-wipillustration.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Badge/Sources/Core/View/Deprecated/BadgeUIView.swift`
- Read on 2026-12-04
- Fingerprint `092521913939`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
