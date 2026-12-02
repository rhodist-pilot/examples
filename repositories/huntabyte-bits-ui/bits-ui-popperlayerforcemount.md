---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/popper-layer/popper-layer-force-mount.svelte:PopperLayerForceMount
name: PopperLayerForceMount
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 55.72
dimensions:
  accessibility: null
  api-design: 0.0286
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.8571
  resilience: 0.1429
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/floating-layer/components/floating-layer-content.svelte:FloatingLayerContent
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/popper-layer/popper-layer.svelte:PopperLayer
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/popper-layer/popper-layer-inner.svelte:PopperLayerInner
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/alert-dialog/components/alert-dialog-content.svelte:AlertDialogContent
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/dialog/components/dialog-content.svelte:DialogContent
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 59fbe3305b0f
---

# PopperLayerForceMount

[← all components](../../README.md) · 55.7 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title PopperLayerForceMount
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["PopperLayerForceMount"]{1.000, 0.029, 0.071, 0.000, 0.857, 1.000, 1.000, 0.143, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 0 of 4 | 3%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 3 · 2 could not be checked | 86% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 14%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 35 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: popper, onEscapeKeydown, escapeKeydownBehavior, preventOverflowTextSelection, id, onPointerDown, onPointerUp, side, sideOffset, align, alignOffset, arrowPadding, avoidCollisions, collisionBoundary, collisionPadding, sticky, hideWhenDetached, updatePositionStrategy, strategy, dir, preventScroll, wrapperId, style, onPlaced, onInteractOutside, onCloseAutoFocus, onOpenAutoFocus, onFocusOutside, interactOutsideBehavior, loop, trapFocus, isValidEvent, customAnchor, isStatic, enabled. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: popper, onEscapeKeydown, escapeKeydownBehavior, preventOverflowTextSelection, id, onPointerDown, onPointerUp, side, sideOffset, align, alignOffset, arrowPadding, avoidCollisions, collisionBoundary, collisionPadding, sticky, hideWhenDetached, updatePositionStrategy, strategy, dir, preventScroll, wrapperId, style, onPlaced, onInteractOutside, onCloseAutoFocus, onOpenAutoFocus, onFocusOutside, interactOutsideBehavior, loop, trapFocus, isValidEvent, customAnchor, isStatic, enabled. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 14% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 14% | Every optional input can be left out without breaking the component. | Add defensive access for the 30 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
PopperLayerInner
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [PopperLayerInner](bits-ui-popperlayerinner.md) | `./popper-layer-inner.svelte` | 56.3 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [TooltipContent](bits-ui-tooltipcontent.md) | 60.8 |
| [LinkPreviewContentStatic](bits-ui-linkpreviewcontentstatic.md) | 61.0 |
| [TooltipContentStatic](bits-ui-tooltipcontentstatic.md) | 61.0 |
| [MenuSubContent](bits-ui-menusubcontent.md) | 61.2 |
| [SelectContentStatic](bits-ui-selectcontentstatic.md) | 61.5 |
| [ContextMenuContent](bits-ui-contextmenucontent.md) | 61.7 |
| [DropdownMenuContentStatic](bits-ui-dropdownmenucontentstatic.md) | 61.7 |
| [MenuContent](bits-ui-menucontent.md) | 61.7 |
| [MenuContentStatic](bits-ui-menucontentstatic.md) | 61.7 |
| [MenuSubContentStatic](bits-ui-menusubcontentstatic.md) | 61.8 |
| [ContextMenuContentStatic](bits-ui-contextmenucontentstatic.md) | 61.8 |
| [DropdownMenuContent](bits-ui-dropdownmenucontent.md) | 61.8 |
| [PopoverContentStatic](bits-ui-popovercontentstatic.md) | 61.8 |
| [LinkPreviewContent](bits-ui-linkpreviewcontent.md) | 61.8 |
| [PopoverContent](bits-ui-popovercontent.md) | 61.8 |
| [SelectContent](bits-ui-selectcontent.md) | 61.8 |

## How it compares

```mermaid
quadrantChart
    title PopperLayerForceMount
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PopperLayerForceMount: [0.93, 0.50] radius: 8, color: #1a7f37
    FloatingLayerContent: [0.82, 0.80]
    PopperLayer: [0.74, 0.61]
    PopperLayerInner: [0.70, 0.54]
    AlertDialogContent: [0.38, 0.90]
    DialogContent: [0.36, 0.90]
    NavigationMenuContentImpl: [0.34, 0.83]
    TooltipContent: [0.08, 0.80]
    ContextMenuContent +2 tied: [0.08, 0.85]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [FloatingLayerContent](bits-ui-floatinglayercontent.md) |
| 0.12 | 1 | [PopperLayer](bits-ui-popperlayer.md) |
| 0.13 | 1 | [PopperLayerInner](bits-ui-popperlayerinner.md) |
| 0.15 | 1 | [AlertDialogContent](bits-ui-alertdialogcontent.md) |
| 0.15 | 1 | [DialogContent](bits-ui-dialogcontent.md) |
| 0.15 | 1 | [NavigationMenuContentImpl](bits-ui-navigationmenucontentimpl.md) |
| 0.17 | 1 | [TooltipContent](bits-ui-tooltipcontent.md) |
| 0.17 | 3 | [ContextMenuContent](bits-ui-contextmenucontent.md), [LinkPreviewContent](bits-ui-linkpreviewcontent.md), [MenuSubContent](bits-ui-menusubcontent.md) |
| 0.17 | 1 | [MenuSubContentStatic](bits-ui-menusubcontentstatic.md) |
| 0.17 | 1 | [PopoverContent](bits-ui-popovercontent.md) |
| 0.18 | 3 | [ContextMenuContentStatic](bits-ui-contextmenucontentstatic.md), [DropdownMenuContent](bits-ui-dropdownmenucontent.md), [PopoverContentStatic](bits-ui-popovercontentstatic.md) |
| 0.18 | 4 | [DropdownMenuContentStatic](bits-ui-dropdownmenucontentstatic.md), [MenuContent](bits-ui-menucontent.md), [MenuContentStatic](bits-ui-menucontentstatic.md), [SelectContent](bits-ui-selectcontent.md) |
| 0.18 | 2 | [MenubarContent](bits-ui-menubarcontent.md), [MenubarContentStatic](bits-ui-menubarcontentstatic.md) |
| 0.18 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.19 | 1 | [SelectContentStatic](bits-ui-selectcontentstatic.md) |
| 0.19 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.19 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.20 | 2 | [LinkPreviewContentStatic](bits-ui-linkpreviewcontentstatic.md), [TooltipContentStatic](bits-ui-tooltipcontentstatic.md) |
| 0.20 | 1 | [TooltipProvider](bits-ui-tooltipprovider.md) |
| 0.21 | 2 | [Button](../mui-base-ui/base-ui-react-button.md), [ComboboxClear](../mui-base-ui/base-ui-react-comboboxclear.md) |
| 0.21 | 1 | [NavigationMenuViewport](bits-ui-navigationmenuviewport.md) |
| 0.21 | 1 | [ScrollArea](docs-scrollarea.md) |
| 0.21 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.21 | 1 | [MenubarMenu](bits-ui-menubarmenu.md) |
| 0.21 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.21 | 1 | [ModeWatcher](../svecosystem-mode-watcher/mode-watcher-modewatcher.md) |
| 0.21 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.22 | 2 | [ComboboxTrigger](../mui-base-ui/base-ui-react-comboboxtrigger.md), [SelectTrigger](../mui-base-ui/base-ui-react-selecttrigger.md) |
| 0.22 | 1 | [ForwardSystemBubble](../ant-design-x/ant-design-x-forwardsystembubble.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/utilities/popper-layer/popper-layer-force-mount.svelte`
- Read on 2026-12-02
- Fingerprint `59fbe3305b0f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
