---
component: haruaki07/phosphor-svelte#lib/IconContext.svelte:IconContext
name: IconContext
repository: haruaki07/phosphor-svelte
origin: installed
owner: haruaki07
ownerSource: manifest
version: 3.1.1
score: 57.45
dimensions:
  accessibility: null
  api-design: 0.2
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.375
  i18n: null
  performance: 0.6667
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - input-defaults
  - input-documentation
  - null-tolerance
  - style-overrides
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/portal/portal.svelte:Portal
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Indeterminate/View/UIKit/SparkUIProgressBarIndeterminate.swift:SparkUIProgressBarIndeterminate
  - huntabyte/bits-ui#docs/src/lib/components/demos/accordion-demo-multiple.svelte:AccordionDemoMultiple
  - huntabyte/bits-ui#docs/src/lib/components/demos/accordion-demo-single.svelte:AccordionDemoSingle
  - leboncoin/spark-ios#Modules/Components/SegmentedGauge/Sources/Core/View/SwiftUI/Subview/SegmentedGaugeMarkedSegmentView.swift:SegmentedGaugeMarkedSegmentView
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 32a13c38bc61
---

# IconContext

[← all components](../../../README.md) · 57.5 · svelte · haruaki07/phosphor-svelte

**Author:** `haruaki07` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title IconContext
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["IconContext"]{1.000, 0.200, 0.375, 0.000, 0.667, 1.000, 1.000, 0.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 20%, below threshold |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, values. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children, values. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
slot  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title IconContext
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    IconContext: [0.93, 0.50] radius: 8, color: #1a7f37
    Portal: [0.82, 0.47]
    SparkUIProgressBarIndeterminate: [0.19, 0.90]
    AccordionDemoMultiple +2 tied: [0.17, 0.63]
    ButtonDemo: [0.15, 0.51]
    FileUploadPreviewPDFViewer +2 tied: [0.14, 0.69]
    Blueprint: [0.12, 0.60]
    PortalConsumer: [0.10, 0.65]
    TooltipProvider: [0.08, 0.57]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.02 | 1 | [Portal](../../huntabyte-bits-ui/bits-ui-portal.md) |
| 0.11 | 1 | [SparkUIProgressBarIndeterminate](../../leboncoin-spark-ios/spark-sparkuiprogressbarindeterminate.md) |
| 0.11 | 3 | [AccordionDemoMultiple](../../huntabyte-bits-ui/docs-accordiondemomultiple.md), [AccordionDemoSingle](../../huntabyte-bits-ui/docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.11 | 1 | [ButtonDemo](../../huntabyte-bits-ui/docs-buttondemo.md) |
| 0.12 | 3 | [FileUploadPreviewPDFViewer](../../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.12 | 1 | [Blueprint](../../huntabyte-bits-ui/docs-blueprint.md) |
| 0.12 | 1 | [PortalConsumer](../../huntabyte-bits-ui/bits-ui-portalconsumer.md) |
| 0.13 | 1 | [TooltipProvider](../../huntabyte-bits-ui/bits-ui-tooltipprovider.md) |
| 0.13 | 1 | [BitsConfig](../../huntabyte-bits-ui/bits-ui-bitsconfig.md) |
| 0.13 | 1 | [FloatingLayer](../../huntabyte-bits-ui/bits-ui-floatinglayer.md) |
| 0.13 | 1 | [DropdownMenuDemoTransition](../../huntabyte-bits-ui/docs-dropdownmenudemotransition.md) |
| 0.13 | 2 | [DialogOpenOnMountTest](../../sveltejs-kit/tests-dialogopenonmounttest.md), [PopoverDemoTransition](../../huntabyte-bits-ui/docs-popoverdemotransition.md) |
| 0.13 | 1 | [FloatingLayerAnchor](../../huntabyte-bits-ui/bits-ui-floatinglayeranchor.md) |
| 0.13 | 1 | [ToggleGroupDemo](../../huntabyte-bits-ui/docs-togglegroupdemo.md) |
| 0.13 | 2 | [AlertDialog](../../huntabyte-bits-ui/bits-ui-alertdialog.md), [Dialog](../../huntabyte-bits-ui/bits-ui-dialog.md) |
| 0.13 | 1 | [EscapeLayer](../../huntabyte-bits-ui/bits-ui-escapelayer.md) |
| 0.14 | 8 | [EmphasizeDim1](../../leboncoin-spark-android/spark-core-emphasizedim1.md), [EmphasizeDim2](../../leboncoin-spark-android/spark-core-emphasizedim2.md), [EmphasizeDim3](../../leboncoin-spark-android/spark-core-emphasizedim3.md), [EmphasizeDim4](../../leboncoin-spark-android/spark-core-emphasizedim4.md), [EmphasizeDim5](../../leboncoin-spark-android/spark-core-emphasizedim5.md), [EmphasizeDisable](../../leboncoin-spark-android/spark-core-emphasizedisable.md) and 2 more |
| 0.14 | 2 | [MenuSub](../../huntabyte-bits-ui/bits-ui-menusub.md), [Popover](../../huntabyte-bits-ui/bits-ui-popover.md) |
| 0.14 | 1 | [SparkTenantTheme](../../leboncoin-spark-android/spark-catalog-sparktenanttheme.md) |
| 0.14 | 1 | [NzCardTab](../../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcardtab.md) |
| 0.14 | 1 | [ContextMenu](../../huntabyte-bits-ui/bits-ui-contextmenu.md) |
| 0.15 | 1 | [TooltipDemoTransition](../../huntabyte-bits-ui/docs-tooltipdemotransition.md) |
| 0.15 | 3 | [ButtonUISpinner](../../leboncoin-spark-ios/spark-buttonuispinner.md), [IconButtonUIView](../../leboncoin-spark-ios/spark-iconbuttonuiview.md), [SegmentedGaugeSegmentMarkerUIView](../../leboncoin-spark-ios/spark-segmentedgaugesegmentmarkeruiview.md) |
| 0.15 | 1 | [MemoChildren](../../react-component-dialog/rc-component-dialog-memochildren.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `lib/IconContext.svelte`
- Read on 2026-12-02
- Fingerprint `32a13c38bc61`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
