---
component: leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Elevation/DropShadow/DropShadowItemView.swift:DropShadowItemView
name: DropShadowItemView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 71.29
dimensions:
  accessibility: null
  api-design: 0.75
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.2857
  i18n: 0.1667
  performance: 1
  resilience: null
  security: 1
  testing: 0.92
  token-compliance: 0.5705
  versioning: null
findings: 10
failing:
  - border-tokens
  - color-tokens
  - component-description
  - composed-content
  - element-access
  - input-documentation
  - style-overrides
  - theme-compatibility
  - translatable-text
  - usage-examples
similar:
  - leboncoin/spark-android#spark-core/src/commonMain/kotlin/com/adevinta/spark/tokens/Layout.kt:Item
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/SwiftUI/ProgressTrackerIndicatorView.swift:ProgressTrackerIndicatorView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Typography/TypographyItemView.swift:TypographyItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Dims/DimItemView.swift:DimItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Layout/LayoutSpacingItemView.swift:LayoutSpacingItemView
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: cd91f17eb4c4
---

# DropShadowItemView

[← all components](../../README.md) · 71.3 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DropShadowItemView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["DropShadowItemView"]{0.571, 0.750, 0.286, 0.920, 1.000, 1.000, 1.000, 0.167, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 5 of 8 | 57%, below threshold |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 3 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 17%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: backgroundColor, itemViewModel. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## What it renders

4 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
VStack   2 styles
├─ Text  text from computed
├─ Text  text from computed  ·  2 styles, 1 hardcoded
└─ self  3 styles, 2 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Text** — 1 hardcoded style value that could come from design tokens.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — 2 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [DropShadowView](sparkdemo-dropshadowview.md) | 72.8 |

## How it compares

```mermaid
quadrantChart
    title DropShadowItemView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DropShadowItemView: [0.93, 0.50] radius: 8, color: #1a7f37
    Item: [0.82, 0.10]
    ProgressTrackerIndicatorView: [0.57, 0.51]
    TypographyItemView: [0.48, 0.46]
    DimItemView: [0.48, 0.46]
    LayoutSpacingItemView: [0.46, 0.46]
    BorderItemView: [0.32, 0.46]
    ColorItemView: [0.13, 0.52]
    BenchmarkExampleItem: [0.08, 0.18]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [Item](../leboncoin-spark-android/spark-core-item.md) |
| 0.20 | 1 | [ProgressTrackerIndicatorView](sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.20 | 1 | [TypographyItemView](sparkdemo-typographyitemview.md) |
| 0.20 | 1 | [DimItemView](sparkdemo-dimitemview.md) |
| 0.20 | 1 | [LayoutSpacingItemView](sparkdemo-layoutspacingitemview.md) |
| 0.21 | 1 | [BorderItemView](sparkdemo-borderitemview.md) |
| 0.21 | 1 | [ColorItemView](sparkdemo-coloritemview.md) |
| 0.22 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.22 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.24 | 2 | [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.24 | 1 | [CustomPortalContainer](../rhodist-pilot-primitives/repo-ssr-testing-customportalcontainer.md) |
| 0.25 | 1 | [ColorItem](../leboncoin-spark-android/spark-core-coloritem.md) |
| 0.25 | 3 | [PulseColorsExample](../leboncoin-spark-android/spark-catalog-pulsecolorsexample.md), [PulseShapesExample](../leboncoin-spark-android/spark-catalog-pulseshapesexample.md), [PulseTimingExample](../leboncoin-spark-android/spark-catalog-pulsetimingexample.md) |
| 0.25 | 1 | [WipIllustration](../leboncoin-spark-android/spark-catalog-wipillustration.md) |
| 0.25 | 1 | [ShakePresetsExample](../leboncoin-spark-android/spark-catalog-shakepresetsexample.md) |
| 0.25 | 2 | [ShapeItem · spark-catalog](../leboncoin-spark-android/spark-catalog-shapeitem.md), [ShapeItem · spark-core](../leboncoin-spark-android/spark-core-shapeitem.md) |
| 0.25 | 1 | [MultiRowExample](../leboncoin-spark-android/spark-catalog-multirowexample.md) |
| 0.25 | 1 | [EnergyRatingExample](../leboncoin-spark-android/spark-catalog-energyratingexample.md) |
| 0.25 | 1 | [BasicPulseExample](../leboncoin-spark-android/spark-catalog-basicpulseexample.md) |
| 0.25 | 1 | [BadgedBoxIntentPreview](../leboncoin-spark-android/spark-badgedboxintentpreview.md) |
| 0.25 | 1 | [FilterExample](../leboncoin-spark-android/spark-catalog-filterexample.md) |
| 0.25 | 1 | [SingleRowExample](../leboncoin-spark-android/spark-catalog-singlerowexample.md) |
| 0.26 | 1 | [InputOTPSlot](sparkcomponentinputotp-inputotpslot.md) |
| 0.26 | 1 | [DevModeView](sparkdemo-devmodeview.md) |
| 0.26 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.26 | 2 | [SwitchOff](../huntabyte-bits-ui/docs-switchoff.md), [SwitchOn](../huntabyte-bits-ui/docs-switchon.md) |
| 0.26 | 1 | [RatingSimpleSample](../leboncoin-spark-android/spark-catalog-ratingsimplesample.md) |
| 0.26 | 2 | [LabeledCheckboxGroupHorizontalExample](../leboncoin-spark-android/spark-catalog-labeledcheckboxgrouphorizontalexample.md), [LabeledRadioButtonGroupHorizontalExample](../leboncoin-spark-android/spark-catalog-labeledradiobuttongrouphorizontalexample.md) |
| 0.26 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.26 | 1 | [MeterDemo](../huntabyte-bits-ui/docs-meterdemo.md) |
| 0.26 | 1 | [CompanyAvatarPlaceholder](../leboncoin-spark-android/spark-companyavatarplaceholder.md) |
| 0.27 | 2 | [SliderDemo](../huntabyte-bits-ui/docs-sliderdemo.md), [SliderDemoVertical](../huntabyte-bits-ui/docs-sliderdemovertical.md) |
| 0.27 | 1 | [PriceLevelExample](../leboncoin-spark-android/spark-catalog-pricelevelexample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Demo/Sources/Core/Scene/Other/Theme/Elevation/DropShadow/DropShadowItemView.swift`
- Read on 2026-12-04
- Fingerprint `cd91f17eb4c4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
