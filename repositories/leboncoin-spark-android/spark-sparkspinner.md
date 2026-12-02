---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/Spinner.kt:SparkSpinner
name: SparkSpinner
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 73.93
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.6875
  i18n: null
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.86
  token-compliance: 0.3333
  versioning: null
findings: 7
failing:
  - color-tokens
  - component-description
  - composed-content
  - few-runtime-dependencies
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/CircularProgressIndicator.kt:SparkCircularProgressIndicator
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt:TextFieldIcon
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/Spinner.kt:Spinner
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progressbar/Progressbar.kt:ProgressbarIndeterminate
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/LinearProgressIndicator.kt:LinearProgressIndicatorIndeterminate
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 7e929f13b0d8
---

# SparkSpinner

[← all components](../../README.md) · 73.9 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkSpinner
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["SparkSpinner"]{0.333, 1.000, 0.688, 0.860, 0.333, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 2 | 33%, below threshold |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 4 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

4 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
CircularProgressIndicator  2 styles
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkSpinner
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkSpinner: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkCircularProgressIndicator: [0.82, 0.78]
    TextFieldIcon: [0.78, 0.61]
    Spinner: [0.52, 0.90]
    ProgressbarIndeterminate: [0.38, 0.88]
    LinearProgressIndicatorIndeterminate: [0.25, 0.90]
    SparkLinearProgressIndicator: [0.18, 0.81]
    Progressbar: [0.17, 0.88]
    SparkProgressbar: [0.08, 0.32]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [SparkCircularProgressIndicator](spark-sparkcircularprogressindicator.md) |
| 0.23 | 1 | [TextFieldIcon](spark-textfieldicon.md) |
| 0.24 | 1 | [Spinner](spark-spinner.md) |
| 0.25 | 1 | [ProgressbarIndeterminate](spark-progressbarindeterminate.md) |
| 0.26 | 1 | [LinearProgressIndicatorIndeterminate](spark-linearprogressindicatorindeterminate.md) |
| 0.26 | 1 | [SparkLinearProgressIndicator](spark-sparklinearprogressindicator.md) |
| 0.26 | 1 | [Progressbar](spark-progressbar.md) |
| 0.26 | 1 | [SparkProgressbar](spark-sparkprogressbar.md) |
| 0.26 | 1 | [LinearProgressIndicator](spark-linearprogressindicator.md) |
| 0.26 | 1 | [CircularProgressIndicator](spark-circularprogressindicator.md) |
| 0.28 | 1 | [Spacer](spark-core-spacer.md) |
| 0.28 | 1 | [Icon](spark-core-icon.md) |
| 0.29 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.29 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.29 | 1 | [Ai](spark-ai.md) |
| 0.30 | 1 | [ChipDashed](spark-chipdashed.md) |
| 0.30 | 1 | [WaSpinner](../shoelace-style-webawesome/awesome-me-webawesome-waspinner.md) |
| 0.30 | 1 | [SparkTag](spark-sparktag.md) |
| 0.30 | 1 | [SparkUIIcon](../leboncoin-spark-ios/spark-sparkuiicon.md) |
| 0.30 | 1 | [FileUploadPreviewWebViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewwebviewer.md) |
| 0.30 | 1 | [SpinnerPreview](spark-spinnerpreview.md) |
| 0.31 | 1 | [Badge](spark-badge.md) |
| 0.31 | 1 | [NavProgressBar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-navprogressbar.md) |
| 0.31 | 1 | [SparkCircularMeter](spark-sparkcircularmeter.md) |
| 0.31 | 1 | [IconDemoScreen](spark-catalog-icondemoscreen.md) |
| 0.31 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.31 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](spark-catalog-navigationtrackingsideeffect.md) |
| 0.31 | 1 | [ButtonImageView](../leboncoin-spark-ios/sparkcomponentbutton-buttonimageview.md) |
| 0.31 | 1 | [SparkUISpinner](../leboncoin-spark-ios/spark-sparkuispinner.md) |
| 0.32 | 1 | [ProgressBarContainerUIView](../leboncoin-spark-ios/spark-progressbarcontaineruiview.md) |
| 0.32 | 1 | [Meter.Track](../leboncoin-spark-web/spark-ui-components-meter-track.md) |
| 0.32 | 1 | [PopoverContent](../huntabyte-bits-ui/docs-popovercontent.md) |
| 0.32 | 1 | [UserAvatar](spark-useravatar.md) |
| 0.32 | 2 | [PropsBindableBadge](../huntabyte-bits-ui/docs-propsbindablebadge.md), [PropsRequiredBadge](../huntabyte-bits-ui/docs-propsrequiredbadge.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/progress/Spinner.kt`
- Read on 2026-12-02
- Fingerprint `7e929f13b0d8`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
