---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/Stepper.kt:StepperFormScaffold
name: StepperFormScaffold
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 79.83
dimensions:
  accessibility: 1
  api-design: 0.8571
  code-quality: 0.7917
  composition: 1
  dependencies: 1
  documentation: 0.6875
  i18n: 0.5556
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.86
  token-compliance: 0.628
  versioning: null
findings: 9
failing:
  - color-tokens
  - few-runtime-dependencies
  - input-documentation
  - input-naming
  - small-files
  - spacing-tokens
  - text-overflow-handling
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/ButtonGroup.kt:ButtonGroupLayout
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/gauge/SegmentedGauge.kt:SparkSegmentedGauge
  - acme/design-system#installed-pods/Sources/Storefront/PriceTag.swift:PriceTag
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/animation/AnimationExamples.kt:ShakeRetriggerExample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/animation/AnimationExamples.kt:CounterBasicExample
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 7b6225199889
---

# StepperFormScaffold

[← all components](../../README.md) · 79.8 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title StepperFormScaffold
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["StepperFormScaffold"]{1.000, 0.628, 0.857, 0.688, 0.860, 0.333, 0.792, 1.000, 0.556, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 4 of 6 | 63% |
| API Design | 0.10 | 70% | 5 of 6 | 86% |
| Documentation | 0.10 | 70% | 5 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 79% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 3 | 56% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: label, helper, required, status, statusMessage, enabled, modifier, content. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: content (slot). |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1048 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Color tokens | Design Token Compliance | 50% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 4 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Column                          text="(dynamic)"
├─ Row
│  ├─ Text                      text from prop  ·  2 styles
│  └─ EmphasizeDim3             when required is true
│     └─ Text                   name "*"  ·  3 styles, 1 hardcoded
└─ ProvideTextStyle
   └─ CompositionLocalProvider
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Text** — 1 hardcoded style value that could come from design tokens.
- (i) **Text** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CompositionLocalProvider | — | _not audited_ |
| [EmphasizeDim3](spark-core-emphasizedim3.md) | — | 65.2 |
| ProvideTextStyle | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [InputForm](spark-inputform.md) | 83.9 |
| [NudgerForm](spark-nudgerform.md) | 83.9 |

## How it compares

```mermaid
quadrantChart
    title StepperFormScaffold
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    StepperFormScaffold: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonGroupLayout: [0.82, 0.17]
    SparkSegmentedGauge: [0.67, 0.38]
    PriceTag: [0.28, 0.18]
    ShakeRetriggerExample: [0.18, 0.10]
    CounterBasicExample: [0.17, 0.10]
    AvatarLetterState: [0.16, 0.43]
    CounterFormattedExample: [0.13, 0.10]
    SparkUIBadge: [0.08, 0.60]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [ButtonGroupLayout](spark-catalog-buttongrouplayout.md) |
| 0.29 | 1 | [SparkSegmentedGauge](spark-sparksegmentedgauge.md) |
| 0.32 | 1 | [PriceTag](../acme-design-system/installed-pods-sources-storefront-pricetag.md) |
| 0.33 | 1 | [ShakeRetriggerExample](spark-catalog-shakeretriggerexample.md) |
| 0.33 | 1 | [CounterBasicExample](spark-catalog-counterbasicexample.md) |
| 0.33 | 1 | [AvatarLetterState](spark-avatarletterstate.md) |
| 0.33 | 1 | [CounterFormattedExample](spark-catalog-counterformattedexample.md) |
| 0.34 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.34 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.34 | 1 | [BenchmarkExampleItem](catalog-benchmarkexampleitem.md) |
| 0.34 | 2 | [CardContent · spark-catalog](spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.34 | 2 | [SparkUIRatingDisplay](../leboncoin-spark-ios/spark-sparkuiratingdisplay.md), [SparkUIXXX](../leboncoin-spark-ios/spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.34 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.34 | 1 | [SparkUISegmentedGauge](../leboncoin-spark-ios/spark-sparkuisegmentedgauge.md) |
| 0.34 | 1 | [CounterComponentsExample](spark-catalog-countercomponentsexample.md) |
| 0.34 | 1 | [Badge.Ribbon](../ant-design-ant-design/antd-badge-ribbon.md) |
| 0.35 | 1 | [LabelledDivider](spark-labelleddivider.md) |
| 0.35 | 1 | [PreviewWrapper](spark-core-previewwrapper.md) |
| 0.35 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.35 | 1 | [PreviewFileTexts](spark-previewfiletexts.md) |
| 0.35 | 1 | [Item](../ant-design-ant-design/antd-item.md) |
| 0.35 | 1 | [SparkUITag](../leboncoin-spark-ios/spark-sparkuitag.md) |
| 0.35 | 1 | [SparkRating](spark-sparkrating.md) |
| 0.35 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.35 | 1 | [BaseSparkTag](spark-basesparktag.md) |
| 0.35 | 1 | [ConfigedTag](spark-catalog-configedtag.md) |
| 0.35 | 1 | [Field](../acme-design-system/fixture-feature-react-composition-field.md) |
| 0.35 | 1 | [ConfiguredHighlightedCard](spark-catalog-configuredhighlightedcard.md) |
| 0.35 | 1 | [EmptyExamplesState](spark-catalog-emptyexamplesstate.md) |
| 0.36 | 1 | [ProgressBarContainerUIView](../leboncoin-spark-ios/spark-progressbarcontaineruiview.md) |
| 0.36 | 1 | [Circle](../ant-design-ant-design/antd-circle.md) |
| 0.36 | 1 | [SupportingText](spark-supportingtext.md) |
| 0.36 | 1 | [WipIllustration](spark-catalog-wipillustration.md) |
| 0.36 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.36 | 1 | [ColorItem](spark-core-coloritem.md) |
| 0.36 | 1 | [FadeInFadeOutWithScale](spark-fadeinfadeoutwithscale.md) |
| 0.36 | 1 | [ShakePresetsExample](spark-catalog-shakepresetsexample.md) |
| 0.36 | 1 | [BadgeUIView](../leboncoin-spark-ios/spark-badgeuiview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/stepper/Stepper.kt`
- Read on 2026-12-02
- Fingerprint `7b6225199889`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
