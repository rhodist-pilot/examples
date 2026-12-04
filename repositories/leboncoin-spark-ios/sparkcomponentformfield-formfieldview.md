---
component: leboncoin/spark-ios#Modules/Components/FormField/Sources/Core/View/SwiftUI/FormFieldView.swift:FormFieldView
name: FormFieldView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 83.57
dimensions:
  accessibility: 1
  api-design: 0.5429
  code-quality: 0.9875
  composition: 0.625
  dependencies: 1
  documentation: 0.7857
  i18n: 0.5
  performance: 1
  resilience: 1
  security: 1
  testing: 0.5
  token-compliance: 1
  versioning: 1
findings: 8
failing:
  - accessibility-tests
  - boolean-input-hygiene
  - edge-case-coverage
  - element-access
  - input-naming
  - style-overrides
  - text-overflow-handling
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/SwiftUI/SparkTag.swift:SparkTag
  - leboncoin/spark-ios#Modules/Components/Card/Sources/Core/Template/AwarenessCard/View/SparkAwarenessCard.swift:SparkAwarenessCard
  - acme/design-system#feature-swiftui-module/Sources/AcmeTag/Tag.swift:Tag
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/SparkBadge.swift:SparkBadge
  - ant-design/ant-design#components/table/hooks/useFilter/FilterDropdown.tsx:FilterDropdown
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 30f4bb8bcdc9
---

# FormFieldView

[← all components](../../README.md) · 83.6 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FormFieldView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FormFieldView"]{1.000, 1.000, 0.543, 0.786, 0.500, 1.000, 0.988, 1.000, 0.500, 1.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 5 of 5 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 54%, below threshold |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 99% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Boolean inputs | API Design | 0% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: isRequired / isTitleRequired. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: component (slot), helperImage (slot). |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## What it renders

14 elements, nested 4 deep: 0 interactive, 8 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
VStack                     accessibilityElement="contain"  ·  accessibilityIdentifier="(dynamic)"  ·  2 styles
├─ SparkAdaptiveStack      when viewModel.formattedTitle is provided or clearButton is provided  ·  2 styles
│  ├─ Text                 when formattedTitle is provided  ·  accessibilityIdentifier="(dynamic)"  ·  accessibilitySortPriority="5"
│  └─ SparkOptionalHStack
│     ├─ Spacer
│     └─ clearButton       when clearButton is provided  ·  accessibilityIdentifier="(dynamic)"  ·  accessibilitySortPriority="4"  ·  2 styles
├─ self                    accessibilitySortPriority="3"
└─ SparkAdaptiveStack      when viewModel.helper is provided or viewModel.secondaryHelper is provided  ·  2 styles
   ├─ HStack               when helper is provided  ·  2 styles
   │  ├─ resizable         when helperImage is true  ·  accessibilityIdentifier="(dynamic)"  ·  accessibilityHidden="true"  ·  3 styles
   │  └─ Text              when helperImage is false  ·  accessibilityIdentifier="(dynamic)"  ·  accessibilitySortPriority="2"  ·  3 styles
   └─ SparkOptionalHStack
      ├─ Spacer
      └─ Text              when secondaryHelper is provided  ·  accessibilityIdentifier="(dynamic)"  ·  accessibilitySortPriority="1"  ·  accessibilityValue="(dynamic)"  ·  3 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **clearButton** — Rhodist could not tell what kind of element \<clearButton> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **resizable** — Rhodist could not tell what kind of element \<resizable> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkAdaptiveStack](sparkcommon-sparkadaptivestack.md) | — | 84.8 |
| [SparkOptionalHStack](sparkcommon-sparkoptionalhstack.md) | — | 83.4 |

## How it compares

```mermaid
quadrantChart
    title FormFieldView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FormFieldView: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkTag: [0.82, 0.45]
    SparkAwarenessCard: [0.69, 0.45]
    Tag: [0.50, 0.42]
    SparkBadge: [0.35, 0.44]
    FilterDropdown: [0.20, 0.10]
    SparkCircularMeter: [0.14, 0.47]
    SparkSlider: [0.10, 0.46]
    SparkSegmentedGauge: [0.08, 0.52]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [SparkTag](sparkcomponenttag-sparktag.md) |
| 0.36 | 1 | [SparkAwarenessCard](sparkcomponentcard-sparkawarenesscard.md) |
| 0.38 | 1 | [Tag](../acme-design-system/acmetag-tag.md) |
| 0.39 | 1 | [SparkBadge](sparkcomponentbadge-sparkbadge.md) |
| 0.41 | 1 | [FilterDropdown](../ant-design-ant-design/antd-filterdropdown.md) |
| 0.41 | 1 | [SparkCircularMeter](sparkcomponentcircularmeter-sparkcircularmeter.md) |
| 0.42 | 1 | [SparkSlider](sparkcomponentslider-sparkslider.md) |
| 0.42 | 1 | [SparkSegmentedGauge](sparkcomponentsegmentedgauge-sparksegmentedgauge.md) |
| 0.42 | 1 | [SparkTabItemRenderer](sparkcomponenttab-sparktabitemrenderer.md) |
| 0.43 | 1 | [StepperFormScaffold](../leboncoin-spark-android/spark-stepperformscaffold.md) |
| 0.43 | 1 | [SparkAdaptiveStack](sparkcommon-sparkadaptivestack.md) |
| 0.44 | 1 | [SupportingText](../leboncoin-spark-android/spark-supportingtext.md) |
| 0.44 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.44 | 1 | [TextFieldView](sparkcomponenttextinput-textfieldview.md) |
| 0.44 | 1 | [SparkCard](sparkcomponentcard-sparkcard.md) |
| 0.44 | 2 | [SparkOptionalHStack](sparkcommon-sparkoptionalhstack.md), [SparkOptionalVStack](sparkcommon-sparkoptionalvstack.md) |
| 0.44 | 1 | [ProgressTrackerIndicatorView](sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.45 | 1 | [CircularSmall](../leboncoin-spark-android/spark-circularsmall.md) |
| 0.45 | 2 | [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.45 | 1 | [TagView](sparkcomponenttag-tagview.md) |
| 0.45 | 1 | [SparkRatingSmall](../leboncoin-spark-android/spark-sparkratingsmall.md) |
| 0.45 | 1 | [Badge](../acme-design-system/acme-react-badge.md) |
| 0.45 | 1 | [SelectionCardContainer](../leboncoin-spark-android/spark-selectioncardcontainer.md) |
| 0.45 | 1 | [SparkStepper](sparkcomponentstepper-sparkstepper.md) |
| 0.46 | 1 | [SparkUISegmentedGauge](spark-sparkuisegmentedgauge.md) |
| 0.46 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.46 | 1 | [BadgedBoxIntentPreview](../leboncoin-spark-android/spark-badgedboxintentpreview.md) |
| 0.46 | 1 | [SparkRating](../leboncoin-spark-android/spark-sparkrating.md) |
| 0.46 | 1 | [PriceTag](../acme-design-system/installed-pods-sources-storefront-pricetag.md) |
| 0.46 | 1 | [BadgeView](sparkcomponentbadge-badgeview.md) |
| 0.46 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.46 | 1 | [Label](../leboncoin-spark-android/spark-label.md) |
| 0.46 | 1 | [LayoutSpacingItemView](sparkdemo-layoutspacingitemview.md) |
| 0.46 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.46 | 1 | [CardHeading](../leboncoin-spark-android/spark-cardheading.md) |
| 0.46 | 1 | [ButtonGroupLayout](../leboncoin-spark-android/spark-catalog-buttongrouplayout.md) |
| 0.46 | 1 | [SparkSpinner](sparkcomponentspinner-sparkspinner.md) |
| 0.46 | 1 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/FormField/Sources/Core/View/SwiftUI/FormFieldView.swift`
- Read on 2026-12-04
- Fingerprint `30f4bb8bcdc9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
