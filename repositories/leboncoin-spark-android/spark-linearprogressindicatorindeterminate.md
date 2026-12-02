---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/LinearProgressIndicator.kt:LinearProgressIndicatorIndeterminate
name: LinearProgressIndicatorIndeterminate
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 88.15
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
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progressbar/Progressbar.kt:ProgressbarIndeterminate
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/LinearProgressIndicator.kt:LinearProgressIndicator
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/CircularProgressIndicator.kt:CircularProgressIndicator
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/Spinner.kt:Spinner
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progressbar/Progressbar.kt:Progressbar
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: ef87ac5ec24b
---

# LinearProgressIndicatorIndeterminate

[← all components](../../README.md) · 88.2 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title LinearProgressIndicatorIndeterminate
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["LinearProgressIndicatorIndeterminate"]{1.000, 1.000, 0.688, 0.860, 0.333, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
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
SparkLinearProgressIndicator
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkLinearProgressIndicator](spark-sparklinearprogressindicator.md) | — | 84.8 |

## How it compares

```mermaid
quadrantChart
    title LinearProgressIndicatorIndeterminate
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    LinearProgressIndicatorIndeterminate: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressbarIndeterminate: [0.82, 0.49]
    LinearProgressIndicator: [0.79, 0.50]
    CircularProgressIndicator: [0.78, 0.49]
    Spinner: [0.70, 0.50]
    Progressbar: [0.57, 0.49]
    Spacer: [0.42, 0.28]
    SpinnerPreview: [0.10, 0.40]
    PopoverContent: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.07 | 1 | [ProgressbarIndeterminate](spark-progressbarindeterminate.md) |
| 0.07 | 1 | [LinearProgressIndicator](spark-linearprogressindicator.md) |
| 0.07 | 1 | [CircularProgressIndicator](spark-circularprogressindicator.md) |
| 0.09 | 1 | [Spinner](spark-spinner.md) |
| 0.10 | 1 | [Progressbar](spark-progressbar.md) |
| 0.12 | 1 | [Spacer](spark-core-spacer.md) |
| 0.17 | 1 | [SpinnerPreview](spark-spinnerpreview.md) |
| 0.17 | 1 | [PopoverContent](../huntabyte-bits-ui/docs-popovercontent.md) |
| 0.17 | 2 | [PropsBindableBadge](../huntabyte-bits-ui/docs-propsbindablebadge.md), [PropsRequiredBadge](../huntabyte-bits-ui/docs-propsrequiredbadge.md) |
| 0.18 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](spark-catalog-navigationtrackingsideeffect.md) |
| 0.18 | 6 | [CheckboxInput](../huntabyte-bits-ui/bits-ui-checkboxinput.md), [DateFieldHiddenInput](../huntabyte-bits-ui/bits-ui-datefieldhiddeninput.md), [RadioGroupInput](../huntabyte-bits-ui/bits-ui-radiogroupinput.md), [RatingGroupInput](../huntabyte-bits-ui/bits-ui-ratinggroupinput.md), [SwitchInput](../huntabyte-bits-ui/bits-ui-switchinput.md), [TimeFieldHiddenInput](../huntabyte-bits-ui/bits-ui-timefieldhiddeninput.md) |
| 0.18 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.18 | 2 | [ScrollAreaScrollbarX](../huntabyte-bits-ui/bits-ui-scrollareascrollbarx.md), [ScrollAreaScrollbarY](../huntabyte-bits-ui/bits-ui-scrollareascrollbary.md) |
| 0.18 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.18 | 3 | [AccordionDemoMultiple](../huntabyte-bits-ui/docs-accordiondemomultiple.md), [AccordionDemoSingle](../huntabyte-bits-ui/docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.18 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.18 | 1 | [SparkLinearProgressIndicator](spark-sparklinearprogressindicator.md) |
| 0.18 | 1 | [ButtonDemo](../huntabyte-bits-ui/docs-buttondemo.md) |
| 0.19 | 1 | [LoadingButton](../ant-design-x/ant-design-x-loadingbutton.md) |
| 0.19 | 1 | [RangeCalendarSpreadPropsTest](../sveltejs-kit/tests-rangecalendarspreadpropstest.md) |
| 0.19 | 1 | [MyCustomElement](../tailwindlabs-headlessui/playground-react-mycustomelement.md) |
| 0.19 | 1 | [DropdownMenuDemoTransition](../huntabyte-bits-ui/docs-dropdownmenudemotransition.md) |
| 0.19 | 1 | [SparkUIProgressBarIndeterminate](../leboncoin-spark-ios/spark-sparkuiprogressbarindeterminate.md) |
| 0.19 | 2 | [DialogOpenOnMountTest](../sveltejs-kit/tests-dialogopenonmounttest.md), [PopoverDemoTransition](../huntabyte-bits-ui/docs-popoverdemotransition.md) |
| 0.19 | 1 | [AcmeElement](../acme-design-system/fixture-feature-lit-base-class-acmeelement.md) |
| 0.19 | 1 | [NzCardTab](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcardtab.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/progress/LinearProgressIndicator.kt`
- Read on 2026-12-02
- Fingerprint `ef87ac5ec24b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
