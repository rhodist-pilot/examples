---
component: leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/Deprecated/BadgeView.swift:BadgeView
name: BadgeView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 67.36
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.7857
  i18n: 0.3333
  performance: 1
  resilience: 1
  security: 1
  testing: 0.5
  token-compliance: 0.1429
  versioning: 1
findings: 11
failing:
  - accessibility-tests
  - border-tokens
  - color-tokens
  - composed-content
  - edge-case-coverage
  - element-access
  - spacing-tokens
  - style-overrides
  - translatable-text
  - typography-tokens
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/SwiftUI/Deprecated/TagView.swift:TagView
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/SparkBadge.swift:SparkBadge
  - leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/Deprecated/SpinnerView.swift:SpinnerView
  - leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/SparkSpinner.swift:SparkSpinner
  - acme/design-system#feature-swiftui-module/Sources/AcmeTag/Tag.swift:Tag
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: a7adeea648d1
---

# BadgeView

[← all components](../../README.md) · 67.4 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title BadgeView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["BadgeView"]{0.143, 0.800, 0.786, 0.500, 1.000, 1.000, 1.000, 0.333, 1.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 5 | 14%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 33%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 1 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Circle  when viewModel.isBadgeEmpty is true  ·  4 styles
Text    text from computed  ·  when viewModel.isBadgeEmpty is false  ·  accessibilityIdentifier="(dynamic)"  ·  5 styles
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title BadgeView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    BadgeView: [0.93, 0.50] radius: 8, color: #1a7f37
    TagView: [0.82, 0.34]
    SparkBadge: [0.67, 0.32]
    SpinnerView: [0.47, 0.55]
    SparkSpinner: [0.30, 0.72]
    Tag: [0.22, 0.45]
    TypographyItemView: [0.13, 0.38]
    LayoutSpacingItemView: [0.10, 0.38]
    SparkTabItemRenderer: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [TagView](sparkcomponenttag-tagview.md) |
| 0.25 | 1 | [SparkBadge](sparkcomponentbadge-sparkbadge.md) |
| 0.26 | 1 | [SpinnerView](sparkcomponentspinner-spinnerview.md) |
| 0.27 | 1 | [SparkSpinner](sparkcomponentspinner-sparkspinner.md) |
| 0.28 | 1 | [Tag](../acme-design-system/acmetag-tag.md) |
| 0.29 | 1 | [TypographyItemView](sparkdemo-typographyitemview.md) |
| 0.29 | 1 | [LayoutSpacingItemView](sparkdemo-layoutspacingitemview.md) |
| 0.29 | 1 | [SparkTabItemRenderer](sparkcomponenttab-sparktabitemrenderer.md) |
| 0.29 | 1 | [BadgeUIView](spark-badgeuiview.md) |
| 0.29 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.29 | 1 | [ProgressTrackerIndicatorView](sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.29 | 1 | [DimItemView](sparkdemo-dimitemview.md) |
| 0.29 | 1 | [BorderItemView](sparkdemo-borderitemview.md) |
| 0.30 | 1 | [RatingStar](../leboncoin-spark-android/spark-ratingstar.md) |
| 0.30 | 1 | [DropShadowItemView](sparkdemo-dropshadowitemview.md) |
| 0.30 | 1 | [Badge · AcmeKit](../acmekit/sources-badge.md) |
| 0.30 | 1 | [Badge · @acme/react](../acme-design-system/acme-react-badge.md) |
| 0.31 | 1 | [Avatar](../acme-design-system/acme-react-avatar.md) |
| 0.31 | 1 | [CompanyAvatarPlaceholder](../leboncoin-spark-android/spark-companyavatarplaceholder.md) |
| 0.31 | 1 | [SparkRatingSmall](../leboncoin-spark-android/spark-sparkratingsmall.md) |
| 0.31 | 1 | [Item](../leboncoin-spark-android/spark-core-item.md) |
| 0.32 | 1 | [ColorItem](../leboncoin-spark-android/spark-core-coloritem.md) |
| 0.32 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.32 | 1 | [TabBackgroundLineDeprecated](sparkcomponenttab-tabbackgroundlinedeprecated.md) |
| 0.32 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.32 | 1 | [ShapeSample](../leboncoin-spark-android/spark-catalog-shapesample.md) |
| 0.32 | 1 | [ColorItemView](sparkdemo-coloritemview.md) |
| 0.33 | 1 | [PriceTag](../acme-design-system/installed-pods-sources-storefront-pricetag.md) |
| 0.33 | 2 | [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.33 | 1 | [CheckboxControlUIView](spark-checkboxcontroluiview.md) |
| 0.33 | 1 | [SparkRating](../leboncoin-spark-android/spark-sparkrating.md) |
| 0.33 | 1 | [EnergyRatingExample](../leboncoin-spark-android/spark-catalog-energyratingexample.md) |
| 0.34 | 1 | [DragHandle](../leboncoin-spark-android/spark-draghandle.md) |
| 0.34 | 1 | [ShakePresetsExample](../leboncoin-spark-android/spark-catalog-shakepresetsexample.md) |
| 0.34 | 1 | [MultiRowExample](../leboncoin-spark-android/spark-catalog-multirowexample.md) |
| 0.34 | 1 | [InputOTPSlot](sparkcomponentinputotp-inputotpslot.md) |
| 0.34 | 2 | [SwitchOff](../huntabyte-bits-ui/docs-switchoff.md), [SwitchOn](../huntabyte-bits-ui/docs-switchon.md) |
| 0.34 | 1 | [DevModeView](sparkdemo-devmodeview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Badge/Sources/Core/View/Deprecated/BadgeView.swift`
- Read on 2026-12-02
- Fingerprint `a7adeea648d1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
