---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/gauge/SegmentedGauge.kt:SparkSegmentedGauge
name: SparkSegmentedGauge
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: 5.1.0
score: 81.34
dimensions:
  accessibility: null
  api-design: 0.75
  code-quality: 0.9847
  composition: 1
  dependencies: 1
  documentation: 0.4375
  i18n: null
  performance: 0
  resilience: 1
  security: 1
  testing: 0.86
  token-compliance: 1
  versioning: null
findings: 8
failing:
  - component-description
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/tabbar/CatalogTabBar.kt:CatalogTabBar
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/snackbars/SnackbarHostAnimationUtils.kt:FadeInFadeOutWithScale
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/Badge.kt:SparkBadge
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/BadgedBox.kt:SparkBadgedBox
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/divider/Divider.kt:LabelledDivider
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 41e0a66ffd36
---

# SparkSegmentedGauge

[← all components](../../README.md) · 81.3 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkSegmentedGauge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SparkSegmentedGauge"]{1.000, 0.750, 0.438, 0.860, 0.000, 0.985, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 2 of 2 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 75% |
| Documentation | 0.10 | 70% | 3 of 7 | 44%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 0 of 1 | 0%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 98% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: segments, size, type, color, showIndicator, modifier, testTag, description. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: description (slot). |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).

## What it renders

5 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
FlowRow              1 styles
├─ Box               1 styles, 1 hardcoded
│  ├─ Row            1 styles
│  └─ Indicator
└─ ProvideTextStyle
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Box** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Indicator | — | _not audited_ |
| ProvideTextStyle | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SparkSegmentedGauge
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkSegmentedGauge: [0.93, 0.50] radius: 8, color: #1a7f37
    CatalogTabBar: [0.82, 0.10]
    FadeInFadeOutWithScale: [0.30, 0.46]
    SparkBadge: [0.30, 0.44]
    SparkBadgedBox: [0.23, 0.50]
    LabelledDivider: [0.19, 0.46]
    SingleExampleShowcase: [0.16, 0.13]
    Space.Addon: [0.12, 0.42]
    ScenarioShowcase: [0.08, 0.12]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.24 | 1 | [FadeInFadeOutWithScale](spark-fadeinfadeoutwithscale.md) |
| 0.24 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.24 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.25 | 1 | [LabelledDivider](spark-labelleddivider.md) |
| 0.25 | 1 | [SingleExampleShowcase](catalog-singleexampleshowcase.md) |
| 0.25 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.26 | 1 | [ScenarioShowcase](catalog-scenarioshowcase.md) |
| 0.27 | 1 | [SparkNavigationBar](spark-sparknavigationbar.md) |
| 0.27 | 1 | [IconUIView](../leboncoin-spark-ios/spark-iconuiview.md) |
| 0.27 | 1 | [SparkToggleLabelledContainer](spark-sparktogglelabelledcontainer.md) |
| 0.27 | 1 | [SlotArea](spark-core-slotarea.md) |
| 0.27 | 1 | [BaseSparkTag](spark-basesparktag.md) |
| 0.27 | 1 | [ButtonGroupLayout](spark-catalog-buttongrouplayout.md) |
| 0.27 | 1 | [Circle](../ant-design-ant-design/antd-circle.md) |
| 0.28 | 1 | [SnackBarContent](spark-snackbarcontent.md) |
| 0.28 | 1 | [SparkUITag](../leboncoin-spark-ios/spark-sparkuitag.md) |
| 0.28 | 1 | [SparkUISegmentedGauge](../leboncoin-spark-ios/spark-sparkuisegmentedgauge.md) |
| 0.28 | 1 | [TabLayout](spark-tablayout.md) |
| 0.28 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.28 | 1 | [CheckboxCardStates](spark-checkboxcardstates.md) |
| 0.28 | 1 | [Indicator](spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.28 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.28 | 1 | [SparkDropdownMenuItem](spark-sparkdropdownmenuitem.md) |
| 0.29 | 1 | [RatingDisplayUIView](../leboncoin-spark-ios/spark-ratingdisplayuiview.md) |
| 0.29 | 1 | [SpinnerUIView](../leboncoin-spark-ios/spark-spinneruiview.md) |
| 0.29 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.29 | 1 | [AllComponentsShowcase](catalog-allcomponentsshowcase.md) |
| 0.29 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.29 | 1 | [CardHeading](spark-cardheading.md) |
| 0.29 | 4 | [SparkHStack](../leboncoin-spark-ios/sparkcommon-sparkhstack.md), [SparkLazyHStack](../leboncoin-spark-ios/sparkcommon-sparklazyhstack.md), [SparkLazyVStack](../leboncoin-spark-ios/sparkcommon-sparklazyvstack.md), [SparkVStack](../leboncoin-spark-ios/sparkcommon-sparkvstack.md) |
| 0.29 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.29 | 1 | [StepperFormScaffold](spark-stepperformscaffold.md) |
| 0.29 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.29 | 2 | [HorizontalRadioButtonCardGroupExample](spark-catalog-horizontalradiobuttoncardgroupexample.md), [RadioButtonCardWithoutToggleExample](spark-catalog-radiobuttoncardwithouttoggleexample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/gauge/SegmentedGauge.kt`
- Read on 2026-12-04
- Fingerprint `41e0a66ffd36`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
