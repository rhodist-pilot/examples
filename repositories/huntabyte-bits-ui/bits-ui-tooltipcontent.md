---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/tooltip/components/tooltip-content.svelte:TooltipContent
name: TooltipContent
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 60.78
dimensions:
  accessibility: null
  api-design: 0.3111
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.7072
  resilience: 0.6667
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - light-dependencies
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/context-menu/components/context-menu-content.svelte:ContextMenuContent
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/link-preview/components/link-preview-content.svelte:LinkPreviewContent
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/menu/components/menu-sub-content.svelte:MenuSubContent
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/menu/components/menu-sub-content-static.svelte:MenuSubContentStatic
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/popover/components/popover-content.svelte:PopoverContent
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0986cc18e65b
---

# TooltipContent

[← all components](../../README.md) · 60.8 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title TooltipContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TooltipContent"]{1.000, 0.311, 0.071, 0.000, 0.707, 0.938, 1.000, 0.667, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 5 | 31%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 3 · 2 could not be checked | 71% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 67% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, child, id, ref, side, sideOffset, align, avoidCollisions, arrowPadding, sticky, strategy, hideWhenDetached, customAnchor, collisionPadding, onInteractOutside, onEscapeKeydown, forceMount, style. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children, child, id, ref, side, sideOffset, align, avoidCollisions, arrowPadding, sticky, strategy, hideWhenDetached, customAnchor, collisionPadding, onInteractOutside, onEscapeKeydown, forceMount, style. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input count | API Design | 20% | The component takes few enough inputs to be understood at a glance. | The component takes 18 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Dependency weight | Performance | 55% | The component delivers little code from outside its own repository. | The component delivers 81.8 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 67% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 1 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
PopperLayerForceMount  when forceMount is true
PopperLayer            when forceMount is false and forceMount is false
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [PopperLayer](bits-ui-popperlayer.md) | `#lib/bits/utilities/popper-layer/popper-layer.svelte` | 57.6 |
| [PopperLayerForceMount](bits-ui-popperlayerforcemount.md) | `#lib/bits/utilities/popper-layer/popper-layer-force-mount.svelte` | 55.7 |

## How it compares

```mermaid
quadrantChart
    title TooltipContent
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TooltipContent: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuContent +2 tied: [0.82, 0.57]
    MenuSubContentStatic: [0.76, 0.59]
    PopoverContent: [0.60, 0.60]
    ContextMenuContentStatic +2 tied: [0.40, 0.59]
    DropdownMenuContentStatic +3 tied: [0.27, 0.58]
    PopperLayerInner: [0.13, 0.10]
    SelectContentStatic: [0.12, 0.56]
    PopperLayer: [0.08, 0.22]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.01 | 3 | [ContextMenuContent](bits-ui-contextmenucontent.md), [LinkPreviewContent](bits-ui-linkpreviewcontent.md), [MenuSubContent](bits-ui-menusubcontent.md) |
| 0.02 | 1 | [MenuSubContentStatic](bits-ui-menusubcontentstatic.md) |
| 0.04 | 1 | [PopoverContent](bits-ui-popovercontent.md) |
| 0.07 | 3 | [ContextMenuContentStatic](bits-ui-contextmenucontentstatic.md), [DropdownMenuContent](bits-ui-dropdownmenucontent.md), [PopoverContentStatic](bits-ui-popovercontentstatic.md) |
| 0.09 | 4 | [DropdownMenuContentStatic](bits-ui-dropdownmenucontentstatic.md), [MenuContent](bits-ui-menucontent.md), [MenuContentStatic](bits-ui-menucontentstatic.md), [SelectContent](bits-ui-selectcontent.md) |
| 0.11 | 1 | [PopperLayerInner](bits-ui-popperlayerinner.md) |
| 0.11 | 1 | [SelectContentStatic](bits-ui-selectcontentstatic.md) |
| 0.11 | 1 | [PopperLayer](bits-ui-popperlayer.md) |
| 0.12 | 1 | [AlertDialogContent](bits-ui-alertdialogcontent.md) |
| 0.12 | 1 | [DialogContent](bits-ui-dialogcontent.md) |
| 0.13 | 2 | [LinkPreviewContentStatic](bits-ui-linkpreviewcontentstatic.md), [TooltipContentStatic](bits-ui-tooltipcontentstatic.md) |
| 0.14 | 1 | [NavigationMenuContentImpl](bits-ui-navigationmenucontentimpl.md) |
| 0.17 | 1 | [PopperLayerForceMount](bits-ui-popperlayerforcemount.md) |
| 0.17 | 2 | [MenubarContent](bits-ui-menubarcontent.md), [MenubarContentStatic](bits-ui-menubarcontentstatic.md) |
| 0.19 | 1 | [FloatingLayerContent](bits-ui-floatinglayercontent.md) |
| 0.21 | 1 | [AvatarImage](bits-ui-avatarimage.md) |
| 0.22 | 1 | [NavigationMenuViewport](bits-ui-navigationmenuviewport.md) |
| 0.22 | 1 | [ModeWatcher](../svecosystem-mode-watcher/mode-watcher-modewatcher.md) |
| 0.22 | 1 | [FocusScope](bits-ui-focusscope.md) |
| 0.23 | 1 | [ScrollAreaScrollbar](bits-ui-scrollareascrollbar.md) |
| 0.23 | 1 | [DismissibleLayer](bits-ui-dismissiblelayer.md) |
| 0.24 | 1 | [SelectItem](bits-ui-selectitem.md) |
| 0.24 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.24 | 1 | [ScrollAreaThumb](bits-ui-scrollareathumb.md) |
| 0.24 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.24 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.24 | 1 | [TextSelectionLayer](bits-ui-textselectionlayer.md) |
| 0.25 | 1 | [MenuRadioItem](bits-ui-menuradioitem.md) |
| 0.25 | 1 | [RatingGroup](bits-ui-ratinggroup.md) |
| 0.25 | 1 | [RadioGroup](bits-ui-radiogroup.md) |
| 0.25 | 1 | [NavigationMenuIndicator](bits-ui-navigationmenuindicator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/tooltip/components/tooltip-content.svelte`
- Read on 2026-12-02
- Fingerprint `0986cc18e65b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
