---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/Badge.kt:Badge
name: Badge
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 83.7
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9236
  composition: 0.75
  dependencies: 1
  documentation: 0.75
  i18n: 0
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.86
  token-compliance: 1
  versioning: null
findings: 7
failing:
  - component-description
  - composed-content
  - few-runtime-dependencies
  - locale-aware-formatting
  - small-files
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/image/Illustration.kt:Illustration
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingLong.kt:RatingFull
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/DismissibleDrawerSheet.kt:DismissibleDrawerSheet
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/ModalDrawerSheet.kt:ModalDrawerSheet
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/DismissibleDrawerSheet.kt:SparkDismissibleDrawerSheet
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: d2314aa12001
---

# Badge

[← all components](../../README.md) · 83.7 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title Badge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Badge"]{1.000, 1.000, 0.750, 0.860, 0.333, 0.924, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 5 of 7 | 75% |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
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
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| File size | Code Quality | 54% | The component is small enough to read in one sitting. | The component is 575 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkBadge
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| SparkBadge | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Badge
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Badge: [0.93, 0.50] radius: 8, color: #1a7f37
    Illustration: [0.82, 0.50]
    RatingFull: [0.74, 0.72]
    DismissibleDrawerSheet +4 tied: [0.48, 0.39]
    ChipDashed: [0.47, 0.63]
    RatingSimple: [0.21, 0.63]
    Spacer: [0.18, 0.10]
    Spinner: [0.12, 0.63]
    RatingSimpleLarge: [0.08, 0.62]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [Illustration](spark-illustration.md) |
| 0.15 | 1 | [RatingFull](spark-ratingfull.md) |
| 0.17 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.17 | 1 | [ChipDashed](spark-chipdashed.md) |
| 0.18 | 1 | [RatingSimple](spark-ratingsimple.md) |
| 0.18 | 1 | [Spacer](spark-core-spacer.md) |
| 0.18 | 1 | [Spinner](spark-spinner.md) |
| 0.19 | 1 | [RatingSimpleLarge](spark-ratingsimplelarge.md) |
| 0.19 | 1 | [ProgressbarIndeterminate](spark-progressbarindeterminate.md) |
| 0.19 | 2 | [Indicator · spark](spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.19 | 1 | [Circular](spark-circular.md) |
| 0.20 | 1 | [Progressbar](spark-progressbar.md) |
| 0.20 | 1 | [Horizontal](spark-horizontal.md) |
| 0.20 | 1 | [NzTreeDropIndicator](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreedropindicator.md) |
| 0.20 | 1 | [NzSiderTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsidertrigger.md) |
| 0.20 | 1 | [Vertical](spark-vertical.md) |
| 0.21 | 1 | [TabGroup](spark-tabgroup.md) |
| 0.21 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.21 | 1 | [SparkUIIcon](../leboncoin-spark-ios/spark-sparkuiicon.md) |
| 0.21 | 1 | [LinearProgressIndicatorIndeterminate](spark-linearprogressindicatorindeterminate.md) |
| 0.21 | 1 | [IconDemoScreen](spark-catalog-icondemoscreen.md) |
| 0.21 | 2 | [ChipOutlined](spark-chipoutlined.md), [ChipTinted](spark-chiptinted.md) |
| 0.22 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.22 | 1 | [NzImageGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimagegroup.md) |
| 0.22 | 1 | [NavHostSpark](spark-catalog-navhostspark.md) |
| 0.22 | 1 | [LinearProgressIndicator](spark-linearprogressindicator.md) |
| 0.22 | 1 | [NavigationBar](spark-navigationbar.md) |
| 0.22 | 1 | [CircularProgressIndicator](spark-circularprogressindicator.md) |
| 0.22 | 1 | [UploadProgress](../tusen-ai-naive-ui/naive-ui-uploadprogress.md) |
| 0.22 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](spark-catalog-navigationtrackingsideeffect.md) |
| 0.22 | 1 | [Icon](spark-core-icon.md) |
| 0.23 | 1 | [SparkUIProgressBar](../leboncoin-spark-ios/spark-sparkuiprogressbar.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/badge/Badge.kt`
- Read on 2026-12-02
- Fingerprint `d2314aa12001`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
