---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingDisplay.kt:RatingDisplay
name: RatingDisplay
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 70.74
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.625
  i18n: 0
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.86
  token-compliance: 0.4
  versioning: null
findings: 8
failing:
  - component-description
  - composed-content
  - few-runtime-dependencies
  - locale-aware-formatting
  - spacing-tokens
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/aspect-ratio/src/aspect-ratio.tsx:AspectRatio
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/TabGroupDefaults.kt:Indicator
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/TabRowDefaults.kt:Indicator
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/tabbar/CatalogTabBar.kt:CatalogTabBar
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/CheckBox.kt:CheckboxCardStates
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 17231527a3d7
---

# RatingDisplay

[← all components](../../README.md) · 70.7 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title RatingDisplay
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["RatingDisplay"]{0.400, 1.000, 0.625, 0.860, 0.333, 1.000, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 2 | 40%, below threshold |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 4 of 7 | 63%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Row  2 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Row** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title RatingDisplay
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RatingDisplay: [0.93, 0.50] radius: 8, color: #1a7f37
    AspectRatio: [0.82, 0.46]
    Indicator · spark +1 tied: [0.40, 0.67]
    CatalogTabBar: [0.26, 0.15]
    CheckboxCardStates: [0.15, 0.52]
    OnlineIndicator: [0.12, 0.66]
    TabBackgroundLineDeprecated: [0.09, 0.52]
    RatingFull · spark: [0.09, 0.90]
    Indicator · spark: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [AspectRatio](../radix-ui-primitives/radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.22 | 2 | [Indicator · spark](spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.23 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.25 | 1 | [CheckboxCardStates](spark-checkboxcardstates.md) |
| 0.25 | 1 | [OnlineIndicator](spark-onlineindicator.md) |
| 0.25 | 1 | [TabBackgroundLineDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabbackgroundlinedeprecated.md) |
| 0.25 | 1 | [RatingFull · spark](spark-ratingfull.md) |
| 0.25 | 1 | [Indicator · spark](spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.25 | 1 | [RatingDisplaySample](spark-catalog-ratingdisplaysample.md) |
| 0.25 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.25 | 2 | [ButtonSample](spark-buttonsample.md), [RatingsScenario](spark-catalog-ratingsscenario.md) |
| 0.26 | 1 | [FileUploadPreviewGroupComponentView](../leboncoin-spark-ios/sparkdemo-fileuploadpreviewgroupcomponentview.md) |
| 0.26 | 1 | [ConfiguredRating](spark-catalog-configuredrating.md) |
| 0.26 | 2 | [LabeledCheckboxGroupExample](spark-catalog-labeledcheckboxgroupexample.md), [LabeledRadioButtonGroupExample](spark-catalog-labeledradiobuttongroupexample.md) |
| 0.26 | 1 | [SingleExampleShowcase](catalog-singleexampleshowcase.md) |
| 0.26 | 1 | [RatingInputSample](spark-catalog-ratinginputsample.md) |
| 0.26 | 4 | [SparkHStack](../leboncoin-spark-ios/sparkcommon-sparkhstack.md), [SparkLazyHStack](../leboncoin-spark-ios/sparkcommon-sparklazyhstack.md), [SparkLazyVStack](../leboncoin-spark-ios/sparkcommon-sparklazyvstack.md), [SparkVStack](../leboncoin-spark-ios/sparkcommon-sparkvstack.md) |
| 0.26 | 1 | [RatingDisplayStar](../leboncoin-spark-web/spark-ui-components-ratingdisplaystar.md) |
| 0.26 | 1 | [DotsIndicatorDot](../leboncoin-spark-ios/sparkcomponentdotsindicator-dotsindicatordot.md) |
| 0.26 | 1 | [AllComponentsShowcase](catalog-allcomponentsshowcase.md) |
| 0.26 | 1 | [WipIllustration](spark-catalog-wipillustration.md) |
| 0.26 | 1 | [RatingFull · spark-catalog](spark-catalog-ratingfull.md) |
| 0.27 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.27 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.27 | 1 | [CircularSmall](spark-circularsmall.md) |
| 0.27 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.27 | 1 | [RatingSimple](spark-ratingsimple.md) |
| 0.27 | 1 | [SparkRating](spark-sparkrating.md) |
| 0.27 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.27 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.27 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.27 | 1 | [RatingSimpleLarge](spark-ratingsimplelarge.md) |
| 0.27 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.27 | 1 | [PopoverViewDeprecated](../leboncoin-spark-ios/sparkcomponentpopover-popoverviewdeprecated.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingDisplay.kt`
- Read on 2026-12-02
- Fingerprint `17231527a3d7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
