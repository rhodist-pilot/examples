---
component: leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/Deprecated/BadgeUIView.swift:BadgeUIView
name: BadgeUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 64.74
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9922
  composition: 0.625
  dependencies: 1
  documentation: 0.4
  i18n: 0.6
  performance: 1
  resilience: null
  security: 1
  testing: 0.5
  token-compliance: 0.1169
  versioning: 1
findings: 10
failing:
  - accessibility-tests
  - border-tokens
  - color-tokens
  - component-description
  - edge-case-coverage
  - style-overrides
  - text-overflow-handling
  - theme-compatibility
  - typography-tokens
  - usage-examples
similar:
  - AcmeKit#Sources/Badge.swift:Badge
  - acme/design-system#installed-pods/Sources/Storefront/PriceTag.swift:PriceTag
  - leboncoin/spark-ios#Modules/Components/Checkbox/Sources/Core/View/UIKit/CheckboxControlUIView.swift:CheckboxControlUIView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Typography/TypographyItemView.swift:TypographyItemView
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/Deprecated/ProgressBarMainUIViewDeprecated.swift:ProgressBarMainUIViewDeprecated
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 449ef2d21b41
---

# BadgeUIView

[← all components](../../README.md) · 64.7 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title BadgeUIView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["BadgeUIView"]{0.117, 1.000, 0.400, 0.500, 1.000, 0.992, 1.000, 0.600, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 5 | 12%, below threshold |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 3 of 5 | 40%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 99% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 60% |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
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
    Badge: [0.82, 0.54]
    PriceTag: [0.47, 0.20]
    CheckboxControlUIView: [0.30, 0.61]
    TypographyItemView: [0.18, 0.52]
    ProgressBarMainUIViewDeprecated: [0.13, 0.90]
    SnackbarUIView: [0.12, 0.17]
    ButtonUIView: [0.12, 0.70]
    SpinnerUIView: [0.08, 0.59]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.07 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.15 | 1 | [PriceTag](../acme-design-system/installed-pods-sources-storefront-pricetag.md) |
| 0.18 | 1 | [CheckboxControlUIView](spark-checkboxcontroluiview.md) |
| 0.21 | 1 | [TypographyItemView](sparkdemo-typographyitemview.md) |
| 0.22 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.22 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.22 | 1 | [ButtonUIView](spark-buttonuiview.md) |
| 0.23 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.23 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.24 | 1 | [BorderItemView](sparkdemo-borderitemview.md) |
| 0.24 | 1 | [DimItemView](sparkdemo-dimitemview.md) |
| 0.24 | 1 | [LayoutSpacingItemView](sparkdemo-layoutspacingitemview.md) |
| 0.24 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.24 | 1 | [ContentView](spark-contentview.md) |
| 0.25 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.25 | 1 | [RatingDisplayUIView](spark-ratingdisplayuiview.md) |
| 0.25 | 1 | [Item](../leboncoin-spark-android/spark-core-item.md) |
| 0.25 | 1 | [RadioButtonToggleUIView](spark-radiobuttontoggleuiview.md) |
| 0.25 | 1 | [SegmentedGaugeSegmentUIView](spark-segmentedgaugesegmentuiview.md) |
| 0.26 | 1 | [DropShadowItemView](sparkdemo-dropshadowitemview.md) |
| 0.26 | 1 | [ProgressTrackerIndicatorView](sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.26 | 1 | [DividerSeparatorUIView](spark-dividerseparatoruiview.md) |
| 0.26 | 1 | [CompanyAvatarPlaceholder](../leboncoin-spark-android/spark-companyavatarplaceholder.md) |
| 0.26 | 1 | [ColorItem](../leboncoin-spark-android/spark-core-coloritem.md) |
| 0.27 | 2 | [SwitchOff](../huntabyte-bits-ui/docs-switchoff.md), [SwitchOn](../huntabyte-bits-ui/docs-switchon.md) |
| 0.27 | 1 | [ProgressTrackerTrackUIView](spark-progresstrackertrackuiview.md) |
| 0.27 | 1 | [InputOTPSlot](sparkcomponentinputotp-inputotpslot.md) |
| 0.27 | 1 | [RatingStarUIView](spark-ratingstaruiview.md) |
| 0.27 | 1 | [FormFieldDynamicUIView](spark-formfielddynamicuiview.md) |
| 0.27 | 1 | [ShapeSample](../leboncoin-spark-android/spark-catalog-shapesample.md) |
| 0.27 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.27 | 1 | [CartBadge](../acme-storefront/acme-storefront-cartbadge.md) |
| 0.27 | 2 | [SliderDemo](../huntabyte-bits-ui/docs-sliderdemo.md), [SliderDemoVertical](../huntabyte-bits-ui/docs-sliderdemovertical.md) |
| 0.28 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.28 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.28 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.28 | 1 | [MeterDemo](../huntabyte-bits-ui/docs-meterdemo.md) |
| 0.28 | 1 | [ButtonUIImageView](spark-buttonuiimageview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Badge/Sources/Core/View/Deprecated/BadgeUIView.swift`
- Read on 2026-12-02
- Fingerprint `449ef2d21b41`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
