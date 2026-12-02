---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/floating-layer/components/floating-layer-anchor.svelte:FloatingLayerAnchor
name: FloatingLayerAnchor
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 59.22
dimensions:
  accessibility: null
  api-design: 0.3667
  code-quality: 0.9375
  composition: 0.625
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.8793
  resilience: 0.2
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - state-coverage
  - style-overrides
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/escape-layer/escape-layer.svelte:EscapeLayer
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/text-selection-layer/text-selection-layer.svelte:TextSelectionLayer
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/dismissible-layer/dismissible-layer.svelte:DismissibleLayer
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/presence-layer/presence-layer.svelte:PresenceLayer
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/focus-scope/focus-scope.svelte:FocusScope
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3544b0c5f14d
---

# FloatingLayerAnchor

[← all components](../../README.md) · 59.2 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title FloatingLayerAnchor
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["FloatingLayerAnchor"]{1.000, 0.367, 0.071, 0.000, 0.879, 0.938, 1.000, 0.200, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 37%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 88% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 20%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, children, virtualEl, ref, tooltip. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: id, children, virtualEl, ref, tooltip. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 20% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 20% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
slot  slot: default
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [MenuSubTrigger](bits-ui-menusubtrigger.md) | 62.5 |
| [MenubarTrigger](bits-ui-menubartrigger.md) | 66.4 |
| [MenuTrigger](bits-ui-menutrigger.md) | 67.1 |
| [PopoverTrigger](bits-ui-popovertrigger.md) | 68.3 |

## How it compares

```mermaid
quadrantChart
    title FloatingLayerAnchor
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FloatingLayerAnchor: [0.93, 0.50] radius: 8, color: #1a7f37
    EscapeLayer: [0.82, 0.54]
    TextSelectionLayer: [0.66, 0.55]
    DismissibleLayer: [0.53, 0.56]
    PresenceLayer: [0.46, 0.47]
    FocusScope: [0.34, 0.90]
    Portal: [0.20, 0.39]
    IconContext: [0.18, 0.49]
    TooltipProvider: [0.08, 0.63]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.02 | 1 | [EscapeLayer](bits-ui-escapelayer.md) |
| 0.05 | 1 | [TextSelectionLayer](bits-ui-textselectionlayer.md) |
| 0.07 | 1 | [DismissibleLayer](bits-ui-dismissiblelayer.md) |
| 0.08 | 1 | [PresenceLayer](bits-ui-presencelayer.md) |
| 0.10 | 1 | [FocusScope](bits-ui-focusscope.md) |
| 0.13 | 1 | [Portal](bits-ui-portal.md) |
| 0.13 | 1 | [IconContext](../haruaki07-phosphor-svelte/i/phosphor-svelte-iconcontext.md) |
| 0.15 | 1 | [TooltipProvider](bits-ui-tooltipprovider.md) |
| 0.16 | 1 | [NavigationMenuViewport](bits-ui-navigationmenuviewport.md) |
| 0.16 | 1 | [ScrollAreaThumb](bits-ui-scrollareathumb.md) |
| 0.16 | 3 | [DatePickerContent](bits-ui-datepickercontent.md), [DatePickerContentStatic](bits-ui-datepickercontentstatic.md), [FloatingLayerArrow](bits-ui-floatinglayerarrow.md) |
| 0.16 | 1 | [ScrollAreaCorner](bits-ui-scrollareacorner.md) |
| 0.17 | 3 | [MenuArrow](bits-ui-menuarrow.md), [PopoverArrow](bits-ui-popoverarrow.md), [TooltipArrow](bits-ui-tooltiparrow.md) |
| 0.17 | 1 | [BitsConfig](bits-ui-bitsconfig.md) |
| 0.18 | 2 | [AlertDialog](bits-ui-alertdialog.md), [Dialog](bits-ui-dialog.md) |
| 0.18 | 2 | [MenubarContent](bits-ui-menubarcontent.md), [MenubarContentStatic](bits-ui-menubarcontentstatic.md) |
| 0.18 | 1 | [ContextMenu](bits-ui-contextmenu.md) |
| 0.18 | 2 | [MenuSub](bits-ui-menusub.md), [Popover](bits-ui-popover.md) |
| 0.18 | 1 | [SparkUIProgressBarIndeterminate](../leboncoin-spark-ios/spark-sparkuiprogressbarindeterminate.md) |
| 0.18 | 3 | [AccordionDemoMultiple](docs-accordiondemomultiple.md), [AccordionDemoSingle](docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.18 | 1 | [Blueprint](docs-blueprint.md) |
| 0.18 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.18 | 1 | [ButtonDemo](docs-buttondemo.md) |
| 0.19 | 1 | [ContextMenuTrigger](bits-ui-contextmenutrigger.md) |
| 0.19 | 1 | [PortalConsumer](bits-ui-portalconsumer.md) |
| 0.19 | 1 | [FloatingLayer](bits-ui-floatinglayer.md) |
| 0.19 | 1 | [Menu](bits-ui-menu.md) |
| 0.19 | 1 | [DropdownMenuDemoTransition](docs-dropdownmenudemotransition.md) |
| 0.19 | 1 | [DialogOpenOnMountTest](../sveltejs-kit/tests-dialogopenonmounttest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/utilities/floating-layer/components/floating-layer-anchor.svelte`
- Read on 2026-12-02
- Fingerprint `3544b0c5f14d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
