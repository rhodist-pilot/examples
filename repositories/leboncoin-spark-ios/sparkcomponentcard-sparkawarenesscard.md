---
component: leboncoin/spark-ios#Modules/Components/Card/Sources/Core/Template/AwarenessCard/View/SparkAwarenessCard.swift:SparkAwarenessCard
name: SparkAwarenessCard
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 79.18
dimensions:
  accessibility: null
  api-design: 0.5556
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.7857
  i18n: null
  performance: 1
  resilience: 0.2857
  security: 1
  testing: 0.5
  token-compliance: 1
  versioning: 1
findings: 8
failing:
  - accessibility-tests
  - edge-case-coverage
  - element-access
  - input-defaults
  - input-naming
  - null-tolerance
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/CircularMeter/Sources/Core/View/SparkCircularMeter.swift:SparkCircularMeter
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/SwiftUI/SparkTag.swift:SparkTag
  - acme/design-system#feature-swiftui-module/Sources/AcmeTag/Tag.swift:Tag
  - leboncoin/spark-ios#Modules/Common/Sources/Core/View/Stack/SwiftUI/ReversibleHStack.swift:ReversibleHStack
  - leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Display/View/SwiftUI/SparkRatingDisplay.swift:SparkRatingDisplay
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 00d7131084ed
---

# SparkAwarenessCard

[← all components](../../README.md) · 79.2 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkAwarenessCard
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SparkAwarenessCard"]{1.000, 0.556, 0.786, 0.500, 1.000, 1.000, 1.000, 0.286, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 4 of 4 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 56%, below threshold |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 29%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: actionLabel (slot), descriptionLabel (slot), icon (slot), titleLabel (slot). |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Missing optional inputs | Resilience & Error Handling | 29% | Every optional input can be left out without breaking the component. | Add defensive access for the 5 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## What it renders

8 elements, nested 4 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkCard          accessibilityIdentifier="(dynamic)"
└─ SparkHStack     2 styles
   ├─ resizable    when sizeCategory.isAccessibilityCategory is false and icon is true  ·  accessibilityHidden="true"
   └─ SparkVStack  4 styles
      ├─ self      1 styles
      ├─ self      1 styles
      ├─ Spacer
      └─ self
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **resizable** — Rhodist could not tell what kind of element \<resizable> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| SparkCard | — | _not audited_ |
| [SparkHStack](sparkcommon-sparkhstack.md) | — | 81.1 |
| [SparkVStack](sparkcommon-sparkvstack.md) | — | 81.1 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SparkAwarenessCard
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkAwarenessCard: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkCircularMeter: [0.82, 0.59]
    SparkTag: [0.31, 0.50]
    Tag: [0.15, 0.40]
    ReversibleHStack: [0.14, 0.57]
    SparkRatingDisplay: [0.12, 0.58]
    SparkTabItemRenderer: [0.11, 0.90]
    SparkSegmentedGauge: [0.10, 0.77]
    ChipContent: [0.08, 0.31]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [SparkCircularMeter](sparkcomponentcircularmeter-sparkcircularmeter.md) |
| 0.32 | 1 | [SparkTag](sparkcomponenttag-sparktag.md) |
| 0.34 | 1 | [Tag](../acme-design-system/acmetag-tag.md) |
| 0.34 | 1 | [ReversibleHStack](sparkcommon-reversiblehstack.md) |
| 0.34 | 1 | [SparkRatingDisplay](sparkcomponentrating-sparkratingdisplay.md) |
| 0.34 | 1 | [SparkTabItemRenderer](sparkcomponenttab-sparktabitemrenderer.md) |
| 0.34 | 1 | [SparkSegmentedGauge](sparkcomponentsegmentedgauge-sparksegmentedgauge.md) |
| 0.35 | 1 | [ChipContent](../leboncoin-spark-android/spark-chipcontent.md) |
| 0.35 | 1 | [Alert.ErrorBoundary](../ant-design-ant-design/antd-alert-errorboundary.md) |
| 0.36 | 1 | [FormFieldView](sparkcomponentformfield-formfieldview.md) |
| 0.36 | 1 | [IconView](sparkcomponenticon-iconview.md) |
| 0.36 | 1 | [TabLayout](../leboncoin-spark-android/spark-tablayout.md) |
| 0.36 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.37 | 1 | [SparkSlider](sparkcomponentslider-sparkslider.md) |
| 0.37 | 1 | [SparkDivider](sparkcomponentdivider-sparkdivider.md) |
| 0.38 | 2 | [SparkOptionalHStack](sparkcommon-sparkoptionalhstack.md), [SparkOptionalVStack](sparkcommon-sparkoptionalvstack.md) |
| 0.38 | 2 | [HorizontalDivider](../leboncoin-spark-android/spark-horizontaldivider.md), [VerticalDivider](../leboncoin-spark-android/spark-verticaldivider.md) |
| 0.38 | 1 | [Stack](../acme-ui-components/fixture-scoring-layout-primitive-stack.md) |
| 0.38 | 4 | [SparkHStack](sparkcommon-sparkhstack.md), [SparkLazyHStack](sparkcommon-sparklazyhstack.md), [SparkLazyVStack](sparkcommon-sparklazyvstack.md), [SparkVStack](sparkcommon-sparkvstack.md) |
| 0.38 | 1 | [ScenarioShowcase](../leboncoin-spark-android/catalog-scenarioshowcase.md) |
| 0.38 | 1 | [Snackbar](sparkcomponentsnackbar-snackbar.md) |
| 0.38 | 1 | [SparkAdaptiveStack](sparkcommon-sparkadaptivestack.md) |
| 0.38 | 1 | [Badge](../acme-design-system/acme-react-badge.md) |
| 0.38 | 2 | [ConfigurationItemView](sparkdemo-configurationitemview.md), [ItemConfigurationView](sparkdemo-itemconfigurationview.md) |
| 0.39 | 1 | [SparkTabItem](sparkcomponenttab-sparktabitem.md) |
| 0.40 | 1 | [SparkSpinner](sparkcomponentspinner-sparkspinner.md) |
| 0.40 | 1 | [TagView](sparkcomponenttag-tagview.md) |
| 0.40 | 1 | [SparkSegmentedControlItemRenderer](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemrenderer.md) |
| 0.40 | 1 | [SparkSegmentedControlItem](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitem.md) |
| 0.40 | 1 | [SubItem](../huntabyte-bits-ui/docs-subitem.md) |
| 0.40 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.40 | 1 | [CardHeading](../leboncoin-spark-android/spark-cardheading.md) |
| 0.40 | 1 | [DemoCodeContainer](../huntabyte-bits-ui/docs-democodecontainer.md) |
| 0.40 | 1 | [BackLayerTransition](../leboncoin-spark-android/spark-catalog-backlayertransition.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Card/Sources/Core/Template/AwarenessCard/View/SparkAwarenessCard.swift`
- Read on 2026-12-04
- Fingerprint `00d7131084ed`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
