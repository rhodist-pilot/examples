---
component: leboncoin/spark-ios#Modules/Common/Sources/Core/Scaled/Stack/SwiftUI/SparkHStack.swift:SparkHStack
name: SparkHStack
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 81.1
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.3809
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.58
  token-compliance: 1
  versioning: 1
findings: 8
failing:
  - accessibility-tests
  - component-description
  - edge-case-coverage
  - element-access
  - input-documentation
  - input-naming
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Common/Sources/Core/Scaled/Stack/SwiftUI/SparkLazyHStack.swift:SparkLazyHStack
  - leboncoin/spark-ios#Modules/Common/Sources/Core/Scaled/Stack/SwiftUI/SparkLazyVStack.swift:SparkLazyVStack
  - leboncoin/spark-ios#Modules/Common/Sources/Core/Scaled/Stack/SwiftUI/SparkVStack.swift:SparkVStack
  - leboncoin/spark-ios#Modules/Common/Sources/Core/View/Stack/SwiftUI/OptionalHStack.swift:SparkOptionalHStack
  - leboncoin/spark-ios#Modules/Common/Sources/Core/View/Stack/SwiftUI/OptionalVStack.swift:SparkOptionalVStack
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 1b5052316527
---

# SparkHStack

[← all components](../../README.md) · 81.1 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkHStack
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SparkHStack"]{1.000, 0.667, 0.381, 0.580, 1.000, 1.000, 1.000, 1.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 2 of 2 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 3 of 6 | 38%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 58%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: content (slot). |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Input documentation | Documentation | 33% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: content, spacing. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
HStack  2 styles
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SparkRatingInput](sparkcomponentrating-sparkratinginput.md) | 76.0 |
| [SparkInputOTP](sparkcomponentinputotp-sparkinputotp.md) | 78.4 |
| [SparkAwarenessCard](sparkcomponentcard-sparkawarenesscard.md) | 79.2 |
| [SparkTag](sparkcomponenttag-sparktag.md) | 79.3 |
| [SparkSlider](sparkcomponentslider-sparkslider.md) | 80.3 |
| [ReversibleHStack](sparkcommon-reversiblehstack.md) | 80.8 |
| [SparkRatingDisplay](sparkcomponentrating-sparkratingdisplay.md) | 81.0 |
| [SparkCircularMeter](sparkcomponentcircularmeter-sparkcircularmeter.md) | 81.4 |

## Measures the same as

Rhodist measured this component as identical to 3 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [SparkLazyHStack](sparkcommon-sparklazyhstack.md) | identical |
| [SparkLazyVStack](sparkcommon-sparklazyvstack.md) | identical |
| [SparkVStack](sparkcommon-sparkvstack.md) | identical |

## How it compares

```mermaid
quadrantChart
    title SparkHStack
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkHStack +3 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkOptionalHStack +1 tied: [0.82, 0.53]
    ScenarioShowcase: [0.52, 0.12]
    SparkSegmentedControlItemAccessibilityRenderer +1 tied: [0.45, 0.49]
    PopoverViewDeprecated: [0.44, 0.40]
    SparkSegmentedControlItemRenderer: [0.42, 0.49]
    CatalogTabBar: [0.20, 0.10]
    TabLayout: [0.09, 0.43]
    ProgressBarContentViewDeprecated: [0.08, 0.48]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 3 | [SparkLazyHStack](sparkcommon-sparklazyhstack.md), [SparkLazyVStack](sparkcommon-sparklazyvstack.md), [SparkVStack](sparkcommon-sparkvstack.md) |
| 0.15 | 2 | [SparkOptionalHStack](sparkcommon-sparkoptionalhstack.md), [SparkOptionalVStack](sparkcommon-sparkoptionalvstack.md) |
| 0.18 | 1 | [ScenarioShowcase](../leboncoin-spark-android/catalog-scenarioshowcase.md) |
| 0.19 | 2 | [SparkSegmentedControlItemAccessibilityRenderer](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemaccessibilityrenderer.md), [SparkTabItemAccessibilityRenderer](sparkcomponenttab-sparktabitemaccessibilityrenderer.md) |
| 0.19 | 1 | [PopoverViewDeprecated](sparkcomponentpopover-popoverviewdeprecated.md) |
| 0.19 | 1 | [SparkSegmentedControlItemRenderer](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemrenderer.md) |
| 0.22 | 1 | [CatalogTabBar](../leboncoin-spark-android/spark-catalog-catalogtabbar.md) |
| 0.23 | 1 | [TabLayout](../leboncoin-spark-android/spark-tablayout.md) |
| 0.23 | 1 | [ProgressBarContentViewDeprecated](sparkcomponentprogressbar-progressbarcontentviewdeprecated.md) |
| 0.23 | 1 | [OnlineIndicator](../leboncoin-spark-android/spark-onlineindicator.md) |
| 0.23 | 1 | [SparkAdaptiveStack](sparkcommon-sparkadaptivestack.md) |
| 0.24 | 1 | [AspectRatio](../radix-ui-primitives/radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.24 | 1 | [SingleExampleShowcase](../leboncoin-spark-android/catalog-singleexampleshowcase.md) |
| 0.24 | 1 | [ReversibleHStack](sparkcommon-reversiblehstack.md) |
| 0.24 | 2 | [ButtonSample](../leboncoin-spark-android/spark-buttonsample.md), [RatingsScenario](../leboncoin-spark-android/spark-catalog-ratingsscenario.md) |
| 0.24 | 1 | [FileUploadPreviewGroupComponentView](sparkdemo-fileuploadpreviewgroupcomponentview.md) |
| 0.24 | 1 | [RatingInputSample](../leboncoin-spark-android/spark-catalog-ratinginputsample.md) |
| 0.24 | 1 | [AllComponentsShowcase](../leboncoin-spark-android/catalog-allcomponentsshowcase.md) |
| 0.24 | 2 | [LabeledCheckboxGroupExample](../leboncoin-spark-android/spark-catalog-labeledcheckboxgroupexample.md), [LabeledRadioButtonGroupExample](../leboncoin-spark-android/spark-catalog-labeledradiobuttongroupexample.md) |
| 0.24 | 1 | [RatingFull](../leboncoin-spark-android/spark-catalog-ratingfull.md) |
| 0.25 | 1 | [SparkSegmentedControlItem](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitem.md) |
| 0.25 | 1 | [RatingDisplaySample](../leboncoin-spark-android/spark-catalog-ratingdisplaysample.md) |
| 0.25 | 1 | [TabBackgroundLineDeprecated](sparkcomponenttab-tabbackgroundlinedeprecated.md) |
| 0.25 | 1 | [CardHeading](../leboncoin-spark-android/spark-cardheading.md) |
| 0.25 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |
| 0.25 | 1 | [SparkTabItem](sparkcomponenttab-sparktabitem.md) |
| 0.25 | 1 | [PopperAnchor](../radix-ui-primitives/radix-ui-react-popper-popperanchor.md) |
| 0.26 | 1 | [RatingDisplay](../leboncoin-spark-android/spark-ratingdisplay.md) |
| 0.26 | 2 | [AnimatedButtons](../leboncoin-spark-web/spark-animatedbuttons.md), [Carousel.Viewport](../leboncoin-spark-web/spark-ui-components-carousel-viewport.md) |
| 0.26 | 1 | [SparkBadgedBox](../leboncoin-spark-android/spark-sparkbadgedbox.md) |
| 0.26 | 1 | [NavigationBarItemLayout](../leboncoin-spark-android/spark-catalog-navigationbaritemlayout.md) |
| 0.26 | 1 | [CommandWrapper](../huntabyte-bits-ui/docs-commandwrapper.md) |
| 0.26 | 1 | [CheckboxProvider](../radix-ui-primitives/radix-ui-react-checkbox-checkboxprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Common/Sources/Core/Scaled/Stack/SwiftUI/SparkHStack.swift`
- Read on 2026-12-04
- Fingerprint `1b5052316527`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
