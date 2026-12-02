---
component: leboncoin/spark-ios#Modules/Components/Snackbar/Sources/Core/View/Deprecated/UIKit/SnackbarUIView.swift:SnackbarUIView
name: SnackbarUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 56.38
dimensions:
  accessibility: 0
  api-design: 0.75
  code-quality: 0.9244
  composition: 0.625
  dependencies: 1
  documentation: 0.3571
  i18n: 1
  performance: 1
  resilience: 0.75
  security: 1
  testing: 0.5
  token-compliance: 0.1
  versioning: 1
findings: 13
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
  - style-overrides
  - theme-compatibility
  - typography-tokens
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/Deprecated/BadgeUIView.swift:BadgeUIView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Dims/DimItemView.swift:DimItemView
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/image/AvatarUser.kt:AvatarLetterState
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Layout/LayoutSpacingItemView.swift:LayoutSpacingItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Border/BorderItemView.swift:BorderItemView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: f2e379bb0d06
---

# SnackbarUIView

[← all components](../../README.md) · 56.4 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SnackbarUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SnackbarUIView"]{0.000, 0.100, 0.750, 0.357, 0.500, 1.000, 0.924, 1.000, 1.000, 0.750, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 0 of 1 · 1 could not be checked | 0%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 6 | 10%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 75% |
| Documentation | 0.10 | 70% | 3 of 6 | 36%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 92% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 75% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Input defaults | API Design | 25% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 25% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: imageView, label, buttonView. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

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
    BadgeUIView: [0.82, 0.68]
    DimItemView: [0.62, 0.69]
    AvatarLetterState: [0.60, 0.90]
    LayoutSpacingItemView: [0.59, 0.69]
    BorderItemView: [0.43, 0.69]
    BadgedBoxIntentPreview: [0.39, 0.81]
    Badge: [0.28, 0.70]
    TypographyItemView: [0.08, 0.69]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [BadgeUIView](spark-badgeuiview.md) |
| 0.23 | 1 | [DimItemView](sparkdemo-dimitemview.md) |
| 0.23 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.23 | 1 | [LayoutSpacingItemView](sparkdemo-layoutspacingitemview.md) |
| 0.23 | 1 | [BorderItemView](sparkdemo-borderitemview.md) |
| 0.23 | 1 | [BadgedBoxIntentPreview](../leboncoin-spark-android/spark-badgedboxintentpreview.md) |
| 0.24 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.24 | 1 | [TypographyItemView](sparkdemo-typographyitemview.md) |
| 0.25 | 1 | [PriceTag](../acme-design-system/installed-pods-sources-storefront-pricetag.md) |
| 0.25 | 1 | [ProgressTrackerIndicatorView](sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.25 | 1 | [DropShadowItemView](sparkdemo-dropshadowitemview.md) |
| 0.25 | 1 | [EmptyExamplesState](../leboncoin-spark-android/spark-catalog-emptyexamplesstate.md) |
| 0.25 | 1 | [ColorItemView](sparkdemo-coloritemview.md) |
| 0.25 | 1 | [SparkUISnackbar](spark-sparkuisnackbar.md) |
| 0.26 | 1 | [WipIllustration](../leboncoin-spark-android/spark-catalog-wipillustration.md) |
| 0.26 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.26 | 1 | [SparkUITag](spark-sparkuitag.md) |
| 0.27 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.27 | 2 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md), [SparkUIXXX](spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.27 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.27 | 1 | [CompanyAvatarPlaceholder](../leboncoin-spark-android/spark-companyavatarplaceholder.md) |
| 0.27 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.27 | 1 | [ProgressTrackerTrackUIView](spark-progresstrackertrackuiview.md) |
| 0.27 | 1 | [SegmentedGaugeSegmentUIView](spark-segmentedgaugesegmentuiview.md) |
| 0.27 | 1 | [SparkUISegmentedGauge](spark-sparkuisegmentedgauge.md) |
| 0.28 | 1 | [ButtonUIView](spark-buttonuiview.md) |
| 0.28 | 1 | [CheckboxControlUIView](spark-checkboxcontroluiview.md) |
| 0.28 | 1 | [CircularSmall](../leboncoin-spark-android/spark-circularsmall.md) |
| 0.28 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.28 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.28 | 1 | [ContentView](spark-contentview.md) |
| 0.29 | 1 | [VerticalAlignmentExample](../leboncoin-spark-android/spark-catalog-verticalalignmentexample.md) |
| 0.29 | 1 | [PreviewFileTexts](../leboncoin-spark-android/spark-previewfiletexts.md) |
| 0.29 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.29 | 1 | [CardHeading](../leboncoin-spark-android/spark-cardheading.md) |
| 0.29 | 1 | [Item](../leboncoin-spark-android/spark-core-item.md) |
| 0.29 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.29 | 1 | [RatingStarUIView](spark-ratingstaruiview.md) |
| 0.29 | 1 | [ColorItem](../leboncoin-spark-android/spark-core-coloritem.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Snackbar/Sources/Core/View/Deprecated/UIKit/SnackbarUIView.swift`
- Read on 2026-12-02
- Fingerprint `f2e379bb0d06`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
