---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt:TextFieldIcon
name: TextFieldIcon
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 77.84
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 0.9511
  composition: 0.75
  dependencies: 1
  documentation: 0.6875
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.86
  token-compliance: 0.3333
  versioning: null
findings: 6
failing:
  - color-tokens
  - composed-content
  - few-runtime-dependencies
  - input-documentation
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/CircularProgressIndicator.kt:SparkCircularProgressIndicator
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/Spinner.kt:SparkSpinner
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/LinearProgressIndicator.kt:SparkLinearProgressIndicator
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/LinearProgressIndicator.kt:LinearProgressIndicatorIndeterminate
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/Spinner.kt:Spinner
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 42113b45f796
---

# TextFieldIcon

[← all components](../../README.md) · 77.8 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title TextFieldIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TextFieldIcon"]{1.000, 0.333, 1.000, 0.688, 0.860, 0.333, 0.951, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 2 | 33%, below threshold |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 5 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 95% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: icon, contentDescription, modifier. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Icon  2 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Icon** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ChipSuggestion](spark-catalog-chipsuggestion.md) | 45.0 |
| [TextFieldWithIcon](spark-catalog-textfieldwithicon.md) | 55.2 |

## How it compares

```mermaid
quadrantChart
    title TextFieldIcon
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TextFieldIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkCircularProgressIndicator: [0.82, 0.74]
    SparkSpinner: [0.49, 0.35]
    SparkLinearProgressIndicator: [0.33, 0.77]
    LinearProgressIndicatorIndeterminate: [0.27, 0.90]
    Spinner: [0.26, 0.90]
    ProgressbarIndeterminate: [0.16, 0.87]
    LinearProgressIndicator: [0.13, 0.90]
    SparkProgressbar: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [SparkCircularProgressIndicator](spark-sparkcircularprogressindicator.md) |
| 0.23 | 1 | [SparkSpinner](spark-sparkspinner.md) |
| 0.24 | 1 | [SparkLinearProgressIndicator](spark-sparklinearprogressindicator.md) |
| 0.24 | 1 | [LinearProgressIndicatorIndeterminate](spark-linearprogressindicatorindeterminate.md) |
| 0.24 | 1 | [Spinner](spark-spinner.md) |
| 0.25 | 1 | [ProgressbarIndeterminate](spark-progressbarindeterminate.md) |
| 0.25 | 1 | [LinearProgressIndicator](spark-linearprogressindicator.md) |
| 0.25 | 1 | [SparkProgressbar](spark-sparkprogressbar.md) |
| 0.26 | 1 | [CircularProgressIndicator](spark-circularprogressindicator.md) |
| 0.26 | 1 | [Progressbar](spark-progressbar.md) |
| 0.27 | 1 | [SparkUIIcon](../leboncoin-spark-ios/spark-sparkuiicon.md) |
| 0.27 | 1 | [Ai](spark-ai.md) |
| 0.28 | 1 | [TextFieldText](spark-textfieldtext.md) |
| 0.28 | 1 | [Icon](spark-core-icon.md) |
| 0.28 | 1 | [Spacer](spark-core-spacer.md) |
| 0.28 | 1 | [SparkTag](spark-sparktag.md) |
| 0.29 | 1 | [Img](../huntabyte-bits-ui/docs-img.md) |
| 0.29 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.29 | 1 | [SpinnerPreview](spark-spinnerpreview.md) |
| 0.30 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.30 | 1 | [FileUploadPreviewWebViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewwebviewer.md) |
| 0.30 | 1 | [Badge](spark-badge.md) |
| 0.30 | 1 | [NavProgressBar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-navprogressbar.md) |
| 0.30 | 1 | [ButtonImageView](../leboncoin-spark-ios/sparkcomponentbutton-buttonimageview.md) |
| 0.30 | 1 | [ChipDashed](spark-chipdashed.md) |
| 0.31 | 1 | [AspectRatioDemo](../huntabyte-bits-ui/docs-aspectratiodemo.md) |
| 0.31 | 1 | [RatingFull](spark-ratingfull.md) |
| 0.31 | 1 | [Rect](../tusen-ai-naive-ui/naive-ui-rect.md) |
| 0.31 | 1 | [UIControlStateImageView](../leboncoin-spark-ios/spark-uicontrolstateimageview.md) |
| 0.31 | 1 | [AvatarImage](../radix-ui-primitives/radix-ui-react-avatar-avatarimage.md) |
| 0.31 | 1 | [Meter.Track](../leboncoin-spark-web/spark-ui-components-meter-track.md) |
| 0.31 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](spark-catalog-navigationtrackingsideeffect.md) |
| 0.31 | 1 | [PreviewFileIcon](spark-previewfileicon.md) |
| 0.31 | 1 | [PopoverContent](../huntabyte-bits-ui/docs-popovercontent.md) |
| 0.31 | 1 | [PropsBindableBadge](../huntabyte-bits-ui/docs-propsbindablebadge.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt`
- Read on 2026-12-02
- Fingerprint `42113b45f796`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
