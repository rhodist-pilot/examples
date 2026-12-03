---
component: acme/design-system#feature-lit-base-class/src/Field/field.component.ts:Field
name: Field
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 1.2.0
score: 87.94
dimensions:
  accessibility: 0.8636
  api-design: 0.6
  code-quality: 0.9167
  composition: 0.8
  dependencies: 1
  documentation: 1
  i18n: 0.7778
  performance: 1
  resilience: 1
  security: 0.8261
  testing: 0.8
  token-compliance: 1
  versioning: null
findings: 8
failing:
  - edge-case-coverage
  - form-integration
  - import-hygiene
  - labels-from-page
  - no-raw-markup
  - text-overflow-handling
  - typed-inputs
  - visual-regression-baseline
similar:
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/Deprecated/BadgeUIView.swift:BadgeUIView
  - AcmeKit#Sources/Badge.swift:Badge
  - acme/storefront#src/components/CartBadge.vue:CartBadge
  - leboncoin/spark-ios#Modules/Components/Snackbar/Sources/Core/View/Deprecated/UIKit/SnackbarUIView.swift:SnackbarUIView
  - acme/storefront#src/components/PromoBanner.vue:PromoBanner
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 51cc5f67abaa
---

# Field

[← all components](../../README.md) · 87.9 · lit · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Field
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Field"]{0.864, 1.000, 0.600, 1.000, 0.800, 1.000, 0.917, 1.000, 0.778, 1.000, 0.800, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 7 | 86% |
| Design Token Compliance | 0.12 | 60% | 7 of 7 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 3 of 3 | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 3 | 78% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put what the page passes — its attributes on the web, the modifier in Jetpack Compose — on the element that carries the component's role, or accept a label and a description as inputs and set them there. |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: label, placeholder, validationMessage, value. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

6 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
div       7 styles, 2 hardcoded
├─ label  text from prop
├─ input  onBlur  ·  aria-describedby="message"  ·  aria-invalid="(dynamic)"  ·  8 styles, 1 hardcoded
├─ slot   slot: suffix
├─ span   text from prop
└─ slot   slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **div** — 2 hardcoded style values that could come from design tokens.
- (~) **input** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Field
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Field: [0.93, 0.50] radius: 8, color: #1a7f37
    BadgeUIView: [0.82, 0.21]
    Badge: [0.73, 0.22]
    CartBadge: [0.58, 0.21]
    SnackbarUIView: [0.52, 0.10]
    PromoBanner: [0.46, 0.12]
    EmptyExamplesState: [0.11, 0.21]
    PriceTag: [0.11, 0.11]
    Callout: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.37 | 1 | [BadgeUIView](../leboncoin-spark-ios/spark-badgeuiview.md) |
| 0.38 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.38 | 1 | [CartBadge](../acme-storefront/acme-storefront-cartbadge.md) |
| 0.38 | 1 | [SnackbarUIView](../leboncoin-spark-ios/spark-snackbaruiview.md) |
| 0.39 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.40 | 1 | [EmptyExamplesState](../leboncoin-spark-android/spark-catalog-emptyexamplesstate.md) |
| 0.40 | 1 | [PriceTag](installed-pods-sources-storefront-pricetag.md) |
| 0.40 | 1 | [Callout](fixture-feature-vue-scss-callout.md) |
| 0.41 | 1 | [DimItemView](../leboncoin-spark-ios/sparkdemo-dimitemview.md) |
| 0.41 | 1 | [LayoutSpacingItemView](../leboncoin-spark-ios/sparkdemo-layoutspacingitemview.md) |
| 0.41 | 1 | [WipIllustration](../leboncoin-spark-android/spark-catalog-wipillustration.md) |
| 0.42 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.42 | 1 | [BorderItemView](../leboncoin-spark-ios/sparkdemo-borderitemview.md) |
| 0.42 | 1 | [Tooltip](acme-react-tooltip.md) |
| 0.42 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.42 | 1 | [ProgressTrackerIndicatorView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.42 | 1 | [DropShadowItemView](../leboncoin-spark-ios/sparkdemo-dropshadowitemview.md) |
| 0.42 | 1 | [CheckboxControlUIView](../leboncoin-spark-ios/spark-checkboxcontroluiview.md) |
| 0.42 | 1 | [Toggle](fixture-feature-webcomponents-host-toggle.md) |
| 0.43 | 1 | [SegmentedGaugeSegmentUIView](../leboncoin-spark-ios/spark-segmentedgaugesegmentuiview.md) |
| 0.43 | 1 | [ColorIndicator](../tusen-ai-naive-ui/naive-ui-colorindicator.md) |
| 0.43 | 2 | [Button · @fixture/calibration-lit](fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](fixture-calibration-webcomponents-button.md) |
| 0.43 | 1 | [ColorPreview](../tusen-ai-naive-ui/naive-ui-colorpreview.md) |
| 0.43 | 1 | [Item](../leboncoin-spark-android/spark-core-item.md) |
| 0.43 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.43 | 1 | [ColorItemView](../leboncoin-spark-ios/sparkdemo-coloritemview.md) |
| 0.43 | 1 | [RatingDisplayUIView](../leboncoin-spark-ios/spark-ratingdisplayuiview.md) |
| 0.44 | 1 | [ColorItem](../leboncoin-spark-android/spark-core-coloritem.md) |
| 0.44 | 1 | [ScrollAreaViewport](../huntabyte-bits-ui/bits-ui-scrollareaviewport.md) |
| 0.44 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.44 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.44 | 1 | [SwitchUIView](../leboncoin-spark-ios/spark-switchuiview.md) |
| 0.44 | 1 | [ContentView](../leboncoin-spark-ios/spark-contentview.md) |
| 0.44 | 1 | [CircularSmall](../leboncoin-spark-android/spark-circularsmall.md) |
| 0.44 | 1 | [ProgressBarMainUIViewDeprecated](../leboncoin-spark-ios/spark-progressbarmainuiviewdeprecated.md) |
| 0.44 | 1 | [Button · @fixture/calibration-vue](fixture-calibration-vue-button.md) |
| 0.44 | 1 | [SparkUIDivider](../leboncoin-spark-ios/spark-sparkuidivider.md) |
| 0.44 | 1 | [ButtonUIView](../leboncoin-spark-ios/spark-buttonuiview.md) |
| 0.44 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-lit-base-class/src/Field/field.component.ts`
- Read on 2026-12-02
- Fingerprint `51cc5f67abaa`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
