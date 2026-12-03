---
component: leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Indeterminate/View/UIKit/SparkUIProgressBarIndeterminate.swift:SparkUIProgressBarIndeterminate
name: SparkUIProgressBarIndeterminate
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 90.09
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.7
  i18n: 0.6
  performance: 1
  resilience: null
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 4
failing:
  - edge-case-coverage
  - style-overrides
  - text-overflow-handling
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/UIKit/SparkUIProgressBar.swift:SparkUIProgressBar
  - haruaki07/phosphor-svelte#lib/IconContext.svelte:IconContext
  - leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/UIKit/Internal/ButtonUISpinner.swift:ButtonUISpinner
  - leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/Deprecated/UIKit/Icon/IconButtonUIView.swift:IconButtonUIView
  - leboncoin/spark-ios#Modules/Components/SegmentedGauge/Sources/Core/View/UIKit/Subview/SegmentedGaugeSegmentMarkerUIView.swift:SegmentedGaugeSegmentMarkerUIView
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: a08d4974b2c6
---

# SparkUIProgressBarIndeterminate

[← all components](../../README.md) · 90.1 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkUIProgressBarIndeterminate
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SparkUIProgressBarIndeterminate"]{1.000, 1.000, 0.700, 0.800, 1.000, 1.000, 1.000, 0.600, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 4 of 5 | 70% |
| Testing | 0.12 | 60% | 3 of 4 | 80% |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 60% |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ProgressBarContainerUIView  accessibilityElement="false"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) | — | 79.0 |

## How it compares

```mermaid
quadrantChart
    title SparkUIProgressBarIndeterminate
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkUIProgressBarIndeterminate: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUIProgressBar: [0.82, 0.49]
    IconContext: [0.50, 0.13]
    ButtonUISpinner +2 tied: [0.45, 0.39]
    Portal: [0.37, 0.10]
    AccordionDemoMultiple +2 tied: [0.20, 0.24]
    ButtonDemo: [0.16, 0.14]
    NzCardTab: [0.09, 0.33]
    FileUploadPreviewPDFViewer +2 tied: [0.08, 0.30]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.09 | 1 | [SparkUIProgressBar](spark-sparkuiprogressbar.md) |
| 0.11 | 1 | [IconContext](../haruaki07-phosphor-svelte/i/phosphor-svelte-iconcontext.md) |
| 0.11 | 3 | [ButtonUISpinner](spark-buttonuispinner.md), [IconButtonUIView](spark-iconbuttonuiview.md), [SegmentedGaugeSegmentMarkerUIView](spark-segmentedgaugesegmentmarkeruiview.md) |
| 0.12 | 1 | [Portal](../huntabyte-bits-ui/bits-ui-portal.md) |
| 0.13 | 3 | [AccordionDemoMultiple](../huntabyte-bits-ui/docs-accordiondemomultiple.md), [AccordionDemoSingle](../huntabyte-bits-ui/docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.13 | 1 | [ButtonDemo](../huntabyte-bits-ui/docs-buttondemo.md) |
| 0.13 | 1 | [NzCardTab](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcardtab.md) |
| 0.13 | 3 | [FileUploadPreviewPDFViewer](sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.14 | 1 | [Dropdown](../tusen-ai-naive-ui/naive-ui-dropdown.md) |
| 0.14 | 1 | [DropdownMenuDemoTransition](../huntabyte-bits-ui/docs-dropdownmenudemotransition.md) |
| 0.14 | 2 | [DialogOpenOnMountTest](../sveltejs-kit/tests-dialogopenonmounttest.md), [PopoverDemoTransition](../huntabyte-bits-ui/docs-popoverdemotransition.md) |
| 0.15 | 1 | [ToggleGroupDemo](../huntabyte-bits-ui/docs-togglegroupdemo.md) |
| 0.15 | 4 | [MockList](../react-component-virtual-list/rc-component-virtual-list-mocklist.md), [NumberFieldDecrement](../mui-base-ui/base-ui-react-numberfielddecrement.md), [NumberFieldIncrement](../mui-base-ui/base-ui-react-numberfieldincrement.md), [OperationNode](../react-component-tabs/rc-component-tabs-operationnode.md) |
| 0.15 | 1 | [Spacer](../leboncoin-spark-android/spark-core-spacer.md) |
| 0.15 | 8 | [EmphasizeDim1](../leboncoin-spark-android/spark-core-emphasizedim1.md), [EmphasizeDim2](../leboncoin-spark-android/spark-core-emphasizedim2.md), [EmphasizeDim3](../leboncoin-spark-android/spark-core-emphasizedim3.md), [EmphasizeDim4](../leboncoin-spark-android/spark-core-emphasizedim4.md), [EmphasizeDim5](../leboncoin-spark-android/spark-core-emphasizedim5.md), [EmphasizeDisable](../leboncoin-spark-android/spark-core-emphasizedisable.md) and 2 more |
| 0.16 | 1 | [SparkTenantTheme](../leboncoin-spark-android/spark-catalog-sparktenanttheme.md) |
| 0.16 | 1 | [NzImageGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimagegroup.md) |
| 0.16 | 1 | [TooltipDemoTransition](../huntabyte-bits-ui/docs-tooltipdemotransition.md) |
| 0.16 | 1 | [AspectRatioDemo](../huntabyte-bits-ui/docs-aspectratiodemo.md) |
| 0.16 | 1 | [PortalConsumer](../huntabyte-bits-ui/bits-ui-portalconsumer.md) |
| 0.16 | 1 | [Blueprint](../huntabyte-bits-ui/docs-blueprint.md) |
| 0.16 | 2 | [MemoChildren](../react-component-dialog/rc-component-dialog-memochildren.md), [PopupContent](../react-component-trigger/rc-component-trigger-popupcontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/ProgressBar/Sources/Core/Indeterminate/View/UIKit/SparkUIProgressBarIndeterminate.swift`
- Read on 2026-12-02
- Fingerprint `a08d4974b2c6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
