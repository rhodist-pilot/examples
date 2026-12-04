---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/SparkTextField.kt:Label
name: Label
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: 5.1.0
score: 60.4
dimensions:
  accessibility: null
  api-design: 0.75
  code-quality: 0.6792
  composition: 0.375
  dependencies: 1
  documentation: 0.375
  i18n: 0.5556
  performance: 0
  resilience: 1
  security: 1
  testing: 0.86
  token-compliance: 0.2743
  versioning: null
findings: 14
failing:
  - component-description
  - composed-content
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - simple-functions
  - small-files
  - spacing-tokens
  - style-overrides
  - text-overflow-handling
  - theme-compatibility
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/SparkTextField.kt:PlaceHolder
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/segmentedcontrol/SegmentedControlExamples.kt:FilterExample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/segmentedcontrol/SegmentedControlExamples.kt:MultiRowExample
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/DevMode/DevModeView.swift:DevModeView
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/segmentedcontrol/SegmentedControlExamples.kt:EnergyRatingExample
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 26755bcc1c35
---

# Label

[← all components](../../README.md) · 60.4 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title Label
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Label"]{0.274, 0.750, 0.375, 0.860, 0.000, 0.679, 1.000, 0.556, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 27%, below threshold |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 0 of 1 | 0%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 68%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 3 | 56% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: text, required. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1777 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Complexity | Code Quality | 45% | No function in the component is too complex to follow. | The most complex function scores 21 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Row               when text is provided  ·  clearAndSetSemantics="true"
├─ Text           text from prop
└─ EmphasizeDim3  when required is true
   └─ Text        name "*"  ·  1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Text** — 1 hardcoded style value that could come from design tokens.
- (i) **Text** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [EmphasizeDim3](spark-core-emphasizedim3.md) | — | 66.6 |

## How it compares

```mermaid
quadrantChart
    title Label
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Label: [0.93, 0.50] radius: 8, color: #1a7f37
    PlaceHolder: [0.82, 0.79]
    FilterExample: [0.18, 0.13]
    MultiRowExample: [0.17, 0.10]
    DevModeView: [0.16, 0.58]
    EnergyRatingExample: [0.15, 0.10]
    SingleRowExample: [0.13, 0.10]
    SupportingText: [0.13, 0.56]
    PriceLevelExample: [0.08, 0.14]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [PlaceHolder](spark-placeholder.md) |
| 0.20 | 1 | [FilterExample](spark-catalog-filterexample.md) |
| 0.20 | 1 | [MultiRowExample](spark-catalog-multirowexample.md) |
| 0.20 | 1 | [DevModeView](../leboncoin-spark-ios/sparkdemo-devmodeview.md) |
| 0.20 | 1 | [EnergyRatingExample](spark-catalog-energyratingexample.md) |
| 0.20 | 1 | [SingleRowExample](spark-catalog-singlerowexample.md) |
| 0.20 | 1 | [SupportingText](spark-supportingtext.md) |
| 0.21 | 1 | [PriceLevelExample](spark-catalog-pricelevelexample.md) |
| 0.21 | 1 | [RatingSimpleSample](spark-catalog-ratingsimplesample.md) |
| 0.22 | 1 | [ShakePresetsExample](spark-catalog-shakepresetsexample.md) |
| 0.22 | 3 | [PulseColorsExample](spark-catalog-pulsecolorsexample.md), [PulseShapesExample](spark-catalog-pulseshapesexample.md), [PulseTimingExample](spark-catalog-pulsetimingexample.md) |
| 0.22 | 2 | [CustomColorsExample](spark-catalog-customcolorsexample.md), [ThreeSegmentTypesExample](spark-catalog-threesegmenttypesexample.md) |
| 0.23 | 1 | [BasicPulseExample](spark-catalog-basicpulseexample.md) |
| 0.23 | 1 | [ContentTypesExample](spark-catalog-contenttypesexample.md) |
| 0.23 | 1 | [CounterBasicExample](spark-catalog-counterbasicexample.md) |
| 0.23 | 1 | [InputOTPSlot](../leboncoin-spark-ios/sparkcomponentinputotp-inputotpslot.md) |
| 0.24 | 1 | [MeterDemo](../huntabyte-bits-ui/docs-meterdemo.md) |
| 0.24 | 1 | [SizesExample](spark-catalog-sizesexample.md) |
| 0.24 | 2 | [SliderDemo](../huntabyte-bits-ui/docs-sliderdemo.md), [SliderDemoVertical](../huntabyte-bits-ui/docs-sliderdemovertical.md) |
| 0.24 | 2 | [SwitchOff](../huntabyte-bits-ui/docs-switchoff.md), [SwitchOn](../huntabyte-bits-ui/docs-switchon.md) |
| 0.24 | 1 | [FiveSegmentTypesExample](spark-catalog-fivesegmenttypesexample.md) |
| 0.24 | 2 | [CardContent · spark-catalog](spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.24 | 2 | [LabeledCheckboxGroupExample](spark-catalog-labeledcheckboxgroupexample.md), [LabeledRadioButtonGroupExample](spark-catalog-labeledradiobuttongroupexample.md) |
| 0.24 | 1 | [FileUploadPreviewGroupComponentView](../leboncoin-spark-ios/sparkdemo-fileuploadpreviewgroupcomponentview.md) |
| 0.24 | 1 | [RatingInputSample](spark-catalog-ratinginputsample.md) |
| 0.24 | 1 | [DotsIndicatorDot](../leboncoin-spark-ios/sparkcomponentdotsindicator-dotsindicatordot.md) |
| 0.25 | 1 | [CounterFormattedExample](spark-catalog-counterformattedexample.md) |
| 0.25 | 1 | [ProgressDemo](../huntabyte-bits-ui/docs-progressdemo.md) |
| 0.25 | 1 | [BenchmarkExampleItem](catalog-benchmarkexampleitem.md) |
| 0.25 | 1 | [RatingFull](spark-catalog-ratingfull.md) |
| 0.25 | 1 | [Colors](spark-core-colors.md) |
| 0.25 | 2 | [ButtonSample](spark-buttonsample.md), [RatingsScenario](spark-catalog-ratingsscenario.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/textfields/SparkTextField.kt`
- Read on 2026-12-04
- Fingerprint `26755bcc1c35`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
