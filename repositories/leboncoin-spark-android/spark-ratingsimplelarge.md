---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingSmall.kt:RatingSimpleLarge
name: RatingSimpleLarge
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 87.96
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.625
  i18n: 1
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.86
  token-compliance: 1
  versioning: null
findings: 6
failing:
  - component-description
  - composed-content
  - few-runtime-dependencies
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingSmall.kt:RatingSimple
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingLong.kt:RatingFull
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/Badge.kt:Badge
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/meter/Meter.kt:Circular
  - leboncoin/spark-android#spark-core/src/commonMain/kotlin/com/adevinta/spark/components/spacer/Spacers.kt:Spacer
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 8974cc72e0e6
---

# RatingSimpleLarge

[← all components](../../README.md) · 88.0 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title RatingSimpleLarge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["RatingSimpleLarge"]{1.000, 1.000, 0.625, 0.860, 0.333, 1.000, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 4 of 7 | 63%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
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
SparkRatingSmall
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkRatingSmall](spark-sparkratingsmall.md) | — | 80.0 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [RatingSimpleSample](spark-catalog-ratingsimplesample.md) | 43.3 |

## How it compares

```mermaid
quadrantChart
    title RatingSimpleLarge
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RatingSimpleLarge: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingSimple: [0.82, 0.50]
    RatingFull: [0.43, 0.57]
    Badge: [0.21, 0.41]
    Circular: [0.20, 0.40]
    Spacer: [0.16, 0.10]
    ChipOutlined +1 tied: [0.15, 0.51]
    Content: [0.12, 0.36]
    CalendarSpreadPropsTest: [0.08, 0.34]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.04 | 1 | [RatingSimple](spark-ratingsimple.md) |
| 0.13 | 1 | [RatingFull](spark-ratingfull.md) |
| 0.19 | 1 | [Badge](spark-badge.md) |
| 0.19 | 1 | [Circular](spark-circular.md) |
| 0.20 | 1 | [Spacer](spark-core-spacer.md) |
| 0.20 | 2 | [ChipOutlined](spark-chipoutlined.md), [ChipTinted](spark-chiptinted.md) |
| 0.21 | 1 | [Content](spark-content.md) |
| 0.22 | 1 | [CalendarSpreadPropsTest](../sveltejs-kit/tests-calendarspreadpropstest.md) |
| 0.22 | 1 | [WaFormatBytes](../shoelace-style-webawesome/awesome-me-webawesome-waformatbytes.md) |
| 0.22 | 1 | [Spinner](spark-spinner.md) |
| 0.22 | 1 | [ChipDashed](spark-chipdashed.md) |
| 0.23 | 1 | [ProgressbarIndeterminate](spark-progressbarindeterminate.md) |
| 0.23 | 1 | [LinearProgressIndicatorIndeterminate](spark-linearprogressindicatorindeterminate.md) |
| 0.23 | 1 | [Illustration](spark-illustration.md) |
| 0.23 | 1 | [SliderTooltip](../ant-design-ant-design/antd-slidertooltip.md) |
| 0.23 | 1 | [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) |
| 0.24 | 1 | [Progressbar](spark-progressbar.md) |
| 0.24 | 1 | [LinearProgressIndicator](spark-linearprogressindicator.md) |
| 0.24 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](spark-catalog-navigationtrackingsideeffect.md) |
| 0.24 | 1 | [CircularProgressIndicator](spark-circularprogressindicator.md) |
| 0.24 | 1 | [PopoverContent](../huntabyte-bits-ui/docs-popovercontent.md) |
| 0.24 | 2 | [Indicator · spark](spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.24 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.24 | 2 | [PropsBindableBadge](../huntabyte-bits-ui/docs-propsbindablebadge.md), [PropsRequiredBadge](../huntabyte-bits-ui/docs-propsrequiredbadge.md) |
| 0.24 | 1 | [TabsTab](../mui-base-ui/base-ui-react-tabstab.md) |
| 0.24 | 1 | [NzImageGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimagegroup.md) |
| 0.24 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.24 | 1 | [SparkUIIcon](../leboncoin-spark-ios/spark-sparkuiicon.md) |
| 0.24 | 1 | [Equation](../tusen-ai-naive-ui/naive-ui-equation.md) |
| 0.24 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.24 | 1 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingSmall.kt`
- Read on 2026-12-02
- Fingerprint `8974cc72e0e6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
