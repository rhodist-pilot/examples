---
component: leboncoin/spark-ios#Modules/Common/Sources/Core/Control/UIView/UIControlStateImageView.swift:UIControlStateImageView
name: UIControlStateImageView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 69.68
dimensions:
  accessibility: 0
  api-design: 0.9
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.5
  i18n: 0
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0.58
  token-compliance: 1
  versioning: 1
findings: 9
failing:
  - accessibility-tests
  - composed-content
  - edge-case-coverage
  - image-name
  - input-defaults
  - input-documentation
  - style-overrides
  - text-overflow-handling
  - usage-examples
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/aspect-ratio-demo.svelte:AspectRatioDemo
  - vendor/chart-kit#dist/index.js:Sparkline
  - huntabyte/bits-ui#docs/src/lib/components/demos/accordion-demo-multiple.svelte:AccordionDemoMultiple
  - huntabyte/bits-ui#docs/src/lib/components/demos/accordion-demo-single.svelte:AccordionDemoSingle
  - leboncoin/spark-ios#Modules/Components/SegmentedGauge/Sources/Core/View/SwiftUI/Subview/SegmentedGaugeMarkedSegmentView.swift:SegmentedGaugeMarkedSegmentView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: "740133030956"
---

# UIControlStateImageView

[← all components](../../README.md) · 69.7 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title UIControlStateImageView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["UIControlStateImageView"]{0.000, 1.000, 0.900, 0.500, 0.580, 1.000, 1.000, 1.000, 0.000, 0.500, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 0 of 1 · 1 could not be checked | 0%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 90% |
| Documentation | 0.10 | 70% | 4 of 6 | 50%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 58%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: isImage, imageChanged. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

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
UIImageView
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title UIControlStateImageView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    UIControlStateImageView: [0.93, 0.50] radius: 8, color: #1a7f37
    AspectRatioDemo: [0.82, 0.43]
    Sparkline: [0.45, 0.43]
    AccordionDemoMultiple +2 tied: [0.35, 0.46]
    ButtonDemo: [0.32, 0.28]
    FileUploadPreviewPDFViewer +2 tied: [0.28, 0.56]
    Img: [0.16, 0.24]
    DropdownMenuDemoTransition: [0.09, 0.31]
    SparkUIProgressBarIndeterminate: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [AspectRatioDemo](../huntabyte-bits-ui/docs-aspectratiodemo.md) |
| 0.19 | 1 | [Sparkline](../vendor-chart-kit/vendor-chart-kit-sparkline.md) |
| 0.19 | 3 | [AccordionDemoMultiple](../huntabyte-bits-ui/docs-accordiondemomultiple.md), [AccordionDemoSingle](../huntabyte-bits-ui/docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.19 | 1 | [ButtonDemo](../huntabyte-bits-ui/docs-buttondemo.md) |
| 0.19 | 3 | [FileUploadPreviewPDFViewer](sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.20 | 1 | [Img](../huntabyte-bits-ui/docs-img.md) |
| 0.20 | 1 | [DropdownMenuDemoTransition](../huntabyte-bits-ui/docs-dropdownmenudemotransition.md) |
| 0.20 | 1 | [SparkUIProgressBarIndeterminate](spark-sparkuiprogressbarindeterminate.md) |
| 0.20 | 2 | [DialogOpenOnMountTest](../sveltejs-kit/tests-dialogopenonmounttest.md), [PopoverDemoTransition](../huntabyte-bits-ui/docs-popoverdemotransition.md) |
| 0.20 | 1 | [ToggleGroupDemo](../huntabyte-bits-ui/docs-togglegroupdemo.md) |
| 0.20 | 4 | [MockList](../react-component-virtual-list/rc-component-virtual-list-mocklist.md), [NumberFieldDecrement](../mui-base-ui/base-ui-react-numberfielddecrement.md), [NumberFieldIncrement](../mui-base-ui/base-ui-react-numberfieldincrement.md), [OperationNode](../react-component-tabs/rc-component-tabs-operationnode.md) |
| 0.20 | 1 | [Spacer](../leboncoin-spark-android/spark-core-spacer.md) |
| 0.21 | 1 | [MultipleContent](../react-component-select/rc-component-select-multiplecontent.md) |
| 0.21 | 2 | [ComboboxItem](../mui-base-ui/base-ui-react-comboboxitem.md), [SelectContent](../react-component-select/rc-component-select-selectcontent.md) |
| 0.21 | 1 | [MenuItem](../react-component-menu/rc-component-menu-menuitem.md) |
| 0.21 | 1 | [NPerformantEllipsis](../tusen-ai-naive-ui/naive-ui-nperformantellipsis.md) |
| 0.21 | 15 | [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md), [AccountBookOutlined](../ant-design-ant-design-icons/ant-design-icons-accountbookoutlined.md), [AccountBookTwoTone](../ant-design-ant-design-icons/ant-design-icons-accountbooktwotone.md), [AimOutlined](../ant-design-ant-design-icons/ant-design-icons-aimoutlined.md), [AlertFilled](../ant-design-ant-design-icons/ant-design-icons-alertfilled.md), [AlertOutlined](../ant-design-ant-design-icons/ant-design-icons-alertoutlined.md) and 9 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 15. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Common/Sources/Core/Control/UIView/UIControlStateImageView.swift`
- Read on 2026-12-02
- Fingerprint `740133030956`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
