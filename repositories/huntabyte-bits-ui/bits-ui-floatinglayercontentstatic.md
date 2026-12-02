---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/floating-layer/components/floating-layer-content-static.svelte:FloatingLayerContentStatic
name: FloatingLayerContentStatic
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 67.3
dimensions:
  accessibility: null
  api-design: 0.7
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.9341
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - input-naming
  - state-coverage
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/portal/portal-consumer.svelte:PortalConsumer
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/floating-layer/components/floating-layer.svelte:FloatingLayer
  - leboncoin/spark-android#spark-core/src/commonMain/kotlin/com/adevinta/spark/tokens/ContentColor.kt:EmphasizeDim1
  - leboncoin/spark-android#spark-core/src/commonMain/kotlin/com/adevinta/spark/tokens/ContentColor.kt:EmphasizeDim2
  - leboncoin/spark-android#spark-core/src/commonMain/kotlin/com/adevinta/spark/tokens/ContentColor.kt:EmphasizeDim3
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1cda1ebfce4a
---

# FloatingLayerContentStatic

[← all components](../../README.md) · 67.3 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title FloatingLayerContentStatic
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["FloatingLayerContentStatic"]{1.000, 0.700, 0.071, 0.000, 0.934, 1.000, 1.000, 1.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 70% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 93% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: content, onPlaced. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: content (slot). |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
slot  slot: content
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [PopperContent](bits-ui-poppercontent.md) | 58.5 |

## How it compares

```mermaid
quadrantChart
    title FloatingLayerContentStatic
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FloatingLayerContentStatic: [0.93, 0.50] radius: 8, color: #1a7f37
    PortalConsumer: [0.82, 0.63]
    FloatingLayer: [0.72, 0.63]
    EmphasizeDim1 +7 tied: [0.60, 0.41]
    SparkTenantTheme · spark-catalog: [0.54, 0.23]
    AccordionDemoMultiple +2 tied: [0.11, 0.52]
    IconToggleButtonSample +1 tied: [0.10, 0.19]
    ButtonDemo: [0.09, 0.10]
    IconContext: [0.08, 0.12]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [PortalConsumer](bits-ui-portalconsumer.md) |
| 0.17 | 1 | [FloatingLayer](bits-ui-floatinglayer.md) |
| 0.17 | 8 | [EmphasizeDim1](../leboncoin-spark-android/spark-core-emphasizedim1.md), [EmphasizeDim2](../leboncoin-spark-android/spark-core-emphasizedim2.md), [EmphasizeDim3](../leboncoin-spark-android/spark-core-emphasizedim3.md), [EmphasizeDim4](../leboncoin-spark-android/spark-core-emphasizedim4.md), [EmphasizeDim5](../leboncoin-spark-android/spark-core-emphasizedim5.md), [EmphasizeDisable](../leboncoin-spark-android/spark-core-emphasizedisable.md) and 2 more |
| 0.18 | 1 | [SparkTenantTheme · spark-catalog](../leboncoin-spark-android/spark-catalog-sparktenanttheme.md) |
| 0.20 | 3 | [AccordionDemoMultiple](docs-accordiondemomultiple.md), [AccordionDemoSingle](docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.20 | 2 | [IconToggleButtonSample](../leboncoin-spark-android/spark-catalog-icontogglebuttonsample.md), [TagSample](../leboncoin-spark-android/spark-catalog-tagsample.md) |
| 0.20 | 1 | [ButtonDemo](docs-buttondemo.md) |
| 0.20 | 1 | [IconContext](../haruaki07-phosphor-svelte/i/phosphor-svelte-iconcontext.md) |
| 0.20 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.21 | 1 | [Portal](bits-ui-portal.md) |
| 0.21 | 1 | [SparkButtonImage](../leboncoin-spark-ios/sparkcomponentbutton-sparkbuttonimage.md) |
| 0.21 | 1 | [DropdownMenuDemoTransition](docs-dropdownmenudemotransition.md) |
| 0.21 | 2 | [DialogOpenOnMountTest](../sveltejs-kit/tests-dialogopenonmounttest.md), [PopoverDemoTransition](docs-popoverdemotransition.md) |
| 0.21 | 1 | [ToggleGroupDemo](docs-togglegroupdemo.md) |
| 0.21 | 1 | [SparkTenantTheme · spark-core](../leboncoin-spark-android/spark-core-sparktenanttheme.md) |
| 0.21 | 1 | [SectionHeadline](../leboncoin-spark-android/spark-sectionheadline.md) |
| 0.22 | 1 | [AlertDialogReplaceContentTest](../sveltejs-kit/tests-alertdialogreplacecontenttest.md) |
| 0.22 | 2 | [MemoChildren](../react-component-dialog/rc-component-dialog-memochildren.md), [PopupContent](../react-component-trigger/rc-component-trigger-popupcontent.md) |
| 0.22 | 1 | [TooltipDemoTransition](docs-tooltipdemotransition.md) |
| 0.22 | 1 | [AspectRatioDemo](docs-aspectratiodemo.md) |
| 0.22 | 1 | [ForcePortalRoot](../tailwindlabs-headlessui/headlessui-react-forceportalroot.md) |
| 0.22 | 1 | [HomeToolbar](docs-hometoolbar.md) |
| 0.23 | 1 | [DropdownMenuInitiallyOpenTest](../sveltejs-kit/tests-dropdownmenuinitiallyopentest.md) |
| 0.23 | 1 | [ButtonImageView](../leboncoin-spark-ios/sparkcomponentbutton-buttonimageview.md) |
| 0.23 | 1 | [ContextIsolator](../ant-design-ant-design/antd-contextisolator.md) |
| 0.23 | 1 | [AppCss](docs-appcss.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/utilities/floating-layer/components/floating-layer-content-static.svelte`
- Read on 2026-12-02
- Fingerprint `1cda1ebfce4a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
