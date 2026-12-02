---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/MiddleText.kt:MiddleText
name: MiddleText
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 75.2
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.375
  i18n: 0.5273
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.86
  token-compliance: 0.5671
  versioning: null
findings: 11
failing:
  - component-description
  - composed-content
  - few-runtime-dependencies
  - input-documentation
  - locale-aware-formatting
  - spacing-tokens
  - text-overflow-handling
  - theme-compatibility
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingLong.kt:SparkRating
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/component/Component.kt:EmptyExamplesState
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/tokens/shapes/ShapeSample.kt:ShapeItem
  - leboncoin/spark-android#spark-core/src/commonMain/kotlin/com/adevinta/spark/tokens/Shape.kt:ShapeItem
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/meter/Meter.kt:CircularSmall
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 8ed4100c4a99
---

# MiddleText

[← all components](../../README.md) · 75.2 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title MiddleText
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MiddleText"]{0.567, 1.000, 0.375, 0.860, 0.333, 1.000, 1.000, 0.527, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 3 of 5 | 57%, below threshold |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 4 | 53% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, enabled, colors, modifier, suffix, placeholder, interactionSource. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Theme compatibility | Design Token Compliance | 14% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 4 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
CompositionLocalProvider
└─ Box                        1 styles, 1 hardcoded
   └─ Row                     5 styles, 5 hardcoded
      ├─ Text                 text from prop  ·  when value is not provided  ·  2 styles, 1 hardcoded
      ├─ AnimatedCounterText  when value is provided  ·  1 styles, 1 hardcoded
      └─ Text                 text from prop  ·  when value is provided and suffix has items  ·  2 styles, 2 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Box** — 1 hardcoded style value that could come from design tokens.
- (~) **Row** — 5 hardcoded style values that could come from design tokens.
- (~) **Text** — 1 hardcoded style value that could come from design tokens.
- (~) **AnimatedCounterText** — 1 hardcoded style value that could come from design tokens.
- (~) **Text** — 2 hardcoded style values that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [AnimatedCounterText](spark-animatedcountertext.md) | — | 83.7 |
| CompositionLocalProvider | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SparkNudger](spark-sparknudger.md) | 82.3 |

## How it compares

```mermaid
quadrantChart
    title MiddleText
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MiddleText: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkRating: [0.82, 0.64]
    EmptyExamplesState: [0.54, 0.33]
    ShapeItem · spark-catalog +1 tied: [0.40, 0.22]
    CircularSmall: [0.35, 0.64]
    HelperText: [0.34, 0.23]
    SectionHeader: [0.14, 0.30]
    BenchmarkExampleItem: [0.14, 0.10]
    WipIllustration: [0.08, 0.27]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [SparkRating](spark-sparkrating.md) |
| 0.28 | 1 | [EmptyExamplesState](spark-catalog-emptyexamplesstate.md) |
| 0.29 | 2 | [ShapeItem · spark-catalog](spark-catalog-shapeitem.md), [ShapeItem · spark-core](spark-core-shapeitem.md) |
| 0.30 | 1 | [CircularSmall](spark-circularsmall.md) |
| 0.30 | 1 | [HelperText](spark-catalog-helpertext.md) |
| 0.32 | 1 | [SectionHeader](spark-catalog-sectionheader.md) |
| 0.32 | 1 | [BenchmarkExampleItem](catalog-benchmarkexampleitem.md) |
| 0.33 | 1 | [WipIllustration](spark-catalog-wipillustration.md) |
| 0.33 | 1 | [SparkRatingSmall](spark-sparkratingsmall.md) |
| 0.33 | 1 | [ButtonGroupLayout](spark-catalog-buttongrouplayout.md) |
| 0.34 | 2 | [CardContent · spark-catalog](spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.34 | 1 | [RatingFull](spark-ratingfull.md) |
| 0.34 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.34 | 1 | [SparkUISegmentedGauge](../leboncoin-spark-ios/spark-sparkuisegmentedgauge.md) |
| 0.34 | 1 | [StatisticNumber](../ant-design-ant-design/antd-statisticnumber.md) |
| 0.35 | 1 | [ColorItemView](../leboncoin-spark-ios/sparkdemo-coloritemview.md) |
| 0.35 | 1 | [RatingDisplay](spark-ratingdisplay.md) |
| 0.35 | 1 | [AvatarLetterState](spark-avatarletterstate.md) |
| 0.35 | 1 | [SparkUITag](../leboncoin-spark-ios/spark-sparkuitag.md) |
| 0.36 | 1 | [PreviewFileTexts](spark-previewfiletexts.md) |
| 0.36 | 2 | [SparkUIRatingDisplay](../leboncoin-spark-ios/spark-sparkuiratingdisplay.md), [SparkUIXXX](../leboncoin-spark-ios/spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.36 | 1 | [Circular](spark-circular.md) |
| 0.36 | 1 | [TextFieldText](spark-textfieldtext.md) |
| 0.36 | 1 | [AccessibleCounterText](spark-catalog-accessiblecountertext.md) |
| 0.36 | 1 | [PriceTag](../acme-storefront/acme-storefront-pricetag.md) |
| 0.36 | 1 | [StepperFormScaffold](spark-stepperformscaffold.md) |
| 0.36 | 1 | [Text](spark-core-text.md) |
| 0.36 | 1 | [SlotMachineNumber](../tusen-ai-naive-ui/naive-ui-slotmachinenumber.md) |
| 0.37 | 2 | [ChipOutlined](spark-chipoutlined.md), [ChipTinted](spark-chiptinted.md) |
| 0.37 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.37 | 1 | [Indicator](spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.37 | 1 | [RatingSimpleLarge](spark-ratingsimplelarge.md) |
| 0.37 | 1 | [Badge](spark-badge.md) |
| 0.37 | 1 | [RatingSimple](spark-ratingsimple.md) |
| 0.37 | 1 | [IconWrapper](../ant-design-ant-design/antd-iconwrapper.md) |
| 0.38 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/MiddleText.kt`
- Read on 2026-12-02
- Fingerprint `8ed4100c4a99`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
