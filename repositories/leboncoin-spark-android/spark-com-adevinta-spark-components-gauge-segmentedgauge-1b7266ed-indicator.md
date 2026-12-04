---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/gauge/SegmentedGauge.kt:Indicator
name: Indicator
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: 5.1.0
score: 73.49
dimensions:
  accessibility: null
  api-design: 0.9
  code-quality: 0.9847
  composition: 0.75
  dependencies: 1
  documentation: 0.4375
  i18n: 0
  performance: 0
  resilience: 1
  security: 1
  testing: 0.86
  token-compliance: 0.7443
  versioning: null
findings: 10
failing:
  - component-description
  - composed-content
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - locale-aware-formatting
  - spacing-tokens
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/gauge/SegmentedGauge.kt:Cell
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/handle/DragHandle.kt:DragHandle
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/segmentedcontrol/SegmentedControlDefaults.kt:Indicator
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/Badge.kt:SparkBadge
  - leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Deprecated/View/UIKit/RatingDisplayUIView.swift:RatingDisplayUIView
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 640d1b8f554b
---

# Indicator

[← all components](../../README.md) · 73.5 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title Indicator
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Indicator"]{0.744, 0.900, 0.438, 0.860, 0.000, 0.985, 1.000, 0.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 5 of 6 | 74% |
| API Design | 0.10 | 70% | 3 of 4 | 90% |
| Documentation | 0.10 | 70% | 3 of 7 | 44%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 0 of 1 | 0%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 98% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 2 of 2 | 100% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: type, customColor, size, visible, offset, transition, modifier, testTag. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Spacer  5 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Spacer** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Indicator
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Indicator · spark: [0.93, 0.50] radius: 8, color: #1a7f37
    Cell: [0.82, 0.64]
    DragHandle: [0.27, 0.70]
    Indicator · spark: [0.27, 0.54]
    SparkBadge: [0.13, 0.59]
    RatingDisplayUIView: [0.13, 0.54]
    StarUIView: [0.10, 0.52]
    ConfigedSegmentedControl: [0.10, 0.10]
    SpinnerUIView: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.11 | 1 | [Cell](spark-cell.md) |
| 0.23 | 1 | [DragHandle](spark-draghandle.md) |
| 0.23 | 1 | [Indicator · spark](spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.26 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.26 | 1 | [RatingDisplayUIView](../leboncoin-spark-ios/spark-ratingdisplayuiview.md) |
| 0.26 | 1 | [StarUIView](../leboncoin-spark-ios/spark-staruiview.md) |
| 0.26 | 1 | [ConfigedSegmentedControl](spark-catalog-configedsegmentedcontrol.md) |
| 0.27 | 1 | [SpinnerUIView](../leboncoin-spark-ios/spark-spinneruiview.md) |
| 0.27 | 2 | [Indicator · spark](spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.27 | 1 | [IconUIView](../leboncoin-spark-ios/spark-iconuiview.md) |
| 0.28 | 1 | [CompanyAvatarPlaceholder](spark-companyavatarplaceholder.md) |
| 0.28 | 1 | [ConfiguredHighlightedCard](spark-catalog-configuredhighlightedcard.md) |
| 0.28 | 1 | [TabBackgroundLineDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabbackgroundlinedeprecated.md) |
| 0.28 | 1 | [SparkUISpinner](../leboncoin-spark-ios/spark-sparkuispinner.md) |
| 0.28 | 1 | [BadgeUIView](../leboncoin-spark-ios/spark-badgeuiview.md) |
| 0.29 | 1 | [ProgressBarContainerUIView](../leboncoin-spark-ios/spark-progressbarcontaineruiview.md) |
| 0.29 | 1 | [Space.Compact](../ant-design-ant-design/antd-space-compact.md) |
| 0.29 | 1 | [Steps](../ant-design-ant-design/antd-components-progress-steps-steps.md) |
| 0.29 | 1 | [OutlinedBorderContainerBox](spark-outlinedbordercontainerbox.md) |
| 0.29 | 1 | [Col](../ant-design-ant-design/antd-col.md) |
| 0.29 | 1 | [CheckboxCardStates](spark-checkboxcardstates.md) |
| 0.29 | 1 | [Progress](../ant-design-ant-design/antd-components-image-progress-progress.md) |
| 0.30 | 1 | [RatingDisplay](spark-ratingdisplay.md) |
| 0.30 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.30 | 1 | [SparkNavigationBar](spark-sparknavigationbar.md) |
| 0.30 | 1 | [Circular](spark-circular.md) |
| 0.30 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.30 | 1 | [Card.Grid](../ant-design-ant-design/antd-card-grid.md) |
| 0.30 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.30 | 1 | [TourPanel](../ant-design-ant-design/antd-tourpanel.md) |
| 0.30 | 1 | [AspectRatio](../radix-ui-primitives/radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.30 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.30 | 1 | [SparkUIRatingInput](../leboncoin-spark-ios/spark-sparkuiratinginput.md) |
| 0.30 | 1 | [CircularSmall](spark-circularsmall.md) |
| 0.30 | 1 | [SparkCard](spark-sparkcard.md) |
| 0.30 | 1 | [SparkAvatarUser](spark-sparkavataruser.md) |
| 0.30 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.31 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.31 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/gauge/SegmentedGauge.kt`
- Read on 2026-12-04
- Fingerprint `640d1b8f554b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
