---
component: leboncoin/spark-ios#Modules/Components/Icon/Sources/Core/View/SparkUIIcon.swift:SparkUIIcon
name: SparkUIIcon
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 86.71
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.7857
  i18n: 0
  performance: 1
  resilience: 1
  security: 1
  testing: 0.5
  token-compliance: 1
  versioning: 1
findings: 5
failing:
  - accessibility-tests
  - composed-content
  - edge-case-coverage
  - text-overflow-handling
  - usage-examples
similar:
  - leboncoin/spark-android#spark-core/src/commonMain/kotlin/com/adevinta/spark/components/spacer/Spacers.kt:Spacer
  - huntabyte/bits-ui#docs/src/lib/components/markdown/img.svelte:Img
  - vendor/chart-kit#dist/index.js:Sparkline
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/ChipDashed.kt:ChipDashed
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/Spinner.kt:Spinner
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 86e122ba41a0
---

# SparkUIIcon

[← all components](../../README.md) · 86.7 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkUIIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUIIcon"]{1.000, 1.000, 1.000, 0.786, 0.500, 1.000, 1.000, 1.000, 0.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 · 1 could not be checked | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIImageView  identifier="(dynamic)"  ·  accessibilityElement="false"
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkUIIcon
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkUIIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    Spacer: [0.82, 0.28]
    Img: [0.52, 0.10]
    Sparkline: [0.44, 0.23]
    ChipDashed: [0.42, 0.52]
    Spinner: [0.37, 0.52]
    ProgressbarIndeterminate: [0.26, 0.51]
    IconDemoScreen: [0.09, 0.17]
    LinearProgressIndicatorIndeterminate: [0.08, 0.52]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [Spacer](../leboncoin-spark-android/spark-core-spacer.md) |
| 0.18 | 1 | [Img](../huntabyte-bits-ui/docs-img.md) |
| 0.19 | 1 | [Sparkline](../vendor-chart-kit/vendor-chart-kit-sparkline.md) |
| 0.19 | 1 | [ChipDashed](../leboncoin-spark-android/spark-chipdashed.md) |
| 0.19 | 1 | [Spinner](../leboncoin-spark-android/spark-spinner.md) |
| 0.20 | 1 | [ProgressbarIndeterminate](../leboncoin-spark-android/spark-progressbarindeterminate.md) |
| 0.21 | 1 | [IconDemoScreen](../leboncoin-spark-android/spark-catalog-icondemoscreen.md) |
| 0.21 | 1 | [LinearProgressIndicatorIndeterminate](../leboncoin-spark-android/spark-linearprogressindicatorindeterminate.md) |
| 0.21 | 1 | [Badge](../leboncoin-spark-android/spark-badge.md) |
| 0.21 | 1 | [AvatarImage](../radix-ui-primitives/radix-ui-react-avatar-avatarimage.md) |
| 0.21 | 1 | [Progressbar](../leboncoin-spark-android/spark-progressbar.md) |
| 0.21 | 1 | [PermanentDrawerSheet](../leboncoin-spark-android/spark-permanentdrawersheet.md) |
| 0.21 | 3 | [FileUploadPreviewPDFViewer](sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.21 | 1 | [AspectRatioDemo](../huntabyte-bits-ui/docs-aspectratiodemo.md) |
| 0.21 | 1 | [UIControlStateImageView](spark-uicontrolstateimageview.md) |
| 0.22 | 1 | [Loading](../tusen-ai-naive-ui/naive-ui-loading.md) |
| 0.22 | 1 | [CircularProgressIndicator](../leboncoin-spark-android/spark-circularprogressindicator.md) |
| 0.22 | 1 | [LinearProgressIndicator](../leboncoin-spark-android/spark-linearprogressindicator.md) |
| 0.22 | 1 | [PopoverContent](../huntabyte-bits-ui/docs-popovercontent.md) |
| 0.22 | 2 | [PropsBindableBadge](../huntabyte-bits-ui/docs-propsbindablebadge.md), [PropsRequiredBadge](../huntabyte-bits-ui/docs-propsrequiredbadge.md) |
| 0.22 | 1 | [ConfirmDialogWrapper](../ant-design-ant-design/antd-confirmdialogwrapper.md) |
| 0.22 | 1 | [LoadingButton](../ant-design-x/ant-design-x-loadingbutton.md) |
| 0.22 | 1 | [NavHostSpark](../leboncoin-spark-android/spark-catalog-navhostspark.md) |
| 0.22 | 1 | [MyCustomElement](../tailwindlabs-headlessui/playground-react-mycustomelement.md) |
| 0.22 | 2 | [MainButton](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-dialog-modal-modalsample-9ccf9745-mainbutton.md), [SupportButton](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-dialog-modal-modalsample-9ccf9745-supportbutton.md) |
| 0.22 | 1 | [SparkUIProgressBarIndeterminate](spark-sparkuiprogressbarindeterminate.md) |
| 0.22 | 1 | [ThemingIcon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-themingicon.md) |
| 0.23 | 1 | [Illustration](../leboncoin-spark-android/spark-illustration.md) |
| 0.23 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.23 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.23 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.23 | 2 | [ScrollAreaScrollbarX](../huntabyte-bits-ui/bits-ui-scrollareascrollbarx.md), [ScrollAreaScrollbarY](../huntabyte-bits-ui/bits-ui-scrollareascrollbary.md) |
| 0.23 | 1 | [CheckboxInput](../huntabyte-bits-ui/bits-ui-checkboxinput.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Icon/Sources/Core/View/SparkUIIcon.swift`
- Read on 2026-12-02
- Fingerprint `86e122ba41a0`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
