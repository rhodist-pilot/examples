---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/link-preview/components/link-preview-content-static.svelte:LinkPreviewContentStatic
name: LinkPreviewContentStatic
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 61.03
dimensions:
  accessibility: null
  api-design: 0.4167
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.7054
  resilience: 0.5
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
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/tooltip/components/tooltip-content-static.svelte:TooltipContentStatic
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/select/components/select-content-static.svelte:SelectContentStatic
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/dropdown-menu/components/dropdown-menu-content-static.svelte:DropdownMenuContentStatic
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/menu/components/menu-content.svelte:MenuContent
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/menu/components/menu-content-static.svelte:MenuContentStatic
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e5755a2b3233
---

# LinkPreviewContentStatic

[← all components](../../README.md) · 61.0 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title LinkPreviewContentStatic
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["LinkPreviewContentStatic"]{1.000, 0.417, 0.071, 0.000, 0.705, 0.938, 1.000, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 42%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 3 · 2 could not be checked | 71% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, child, id, ref, onInteractOutside, onEscapeKeydown, forceMount, style. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children, child, id, ref, onInteractOutside, onEscapeKeydown, forceMount, style. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 6 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Dependency weight | Performance | 54% | The component delivers little code from outside its own repository. | The component delivers 83.5 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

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

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [TooltipContentStatic](bits-ui-tooltipcontentstatic.md) | identical |

## How it compares

```mermaid
quadrantChart
    title LinkPreviewContentStatic
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    LinkPreviewContentStatic +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectContentStatic: [0.82, 0.57]
    DropdownMenuContentStatic +3 tied: [0.66, 0.60]
    ContextMenuContentStatic +2 tied: [0.49, 0.61]
    PopoverContent: [0.26, 0.62]
    ScrollAreaScrollbar: [0.17, 0.31]
    MenuSubContentStatic: [0.14, 0.61]
    ContextMenuContent +2 tied: [0.10, 0.58]
    MenubarContent +1 tied: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [TooltipContentStatic](bits-ui-tooltipcontentstatic.md) |
| 0.02 | 1 | [SelectContentStatic](bits-ui-selectcontentstatic.md) |
| 0.05 | 4 | [DropdownMenuContentStatic](bits-ui-dropdownmenucontentstatic.md), [MenuContent](bits-ui-menucontent.md), [MenuContentStatic](bits-ui-menucontentstatic.md), [SelectContent](bits-ui-selectcontent.md) |
| 0.07 | 3 | [ContextMenuContentStatic](bits-ui-contextmenucontentstatic.md), [DropdownMenuContent](bits-ui-dropdownmenucontent.md), [PopoverContentStatic](bits-ui-popovercontentstatic.md) |
| 0.10 | 1 | [PopoverContent](bits-ui-popovercontent.md) |
| 0.11 | 1 | [ScrollAreaScrollbar](bits-ui-scrollareascrollbar.md) |
| 0.12 | 1 | [MenuSubContentStatic](bits-ui-menusubcontentstatic.md) |
| 0.12 | 3 | [ContextMenuContent](bits-ui-contextmenucontent.md), [LinkPreviewContent](bits-ui-linkpreviewcontent.md), [MenuSubContent](bits-ui-menusubcontent.md) |
| 0.13 | 2 | [MenubarContent](bits-ui-menubarcontent.md), [MenubarContentStatic](bits-ui-menubarcontentstatic.md) |
| 0.13 | 1 | [TooltipContent](bits-ui-tooltipcontent.md) |
| 0.13 | 1 | [NavigationMenuViewport](bits-ui-navigationmenuviewport.md) |
| 0.14 | 1 | [NavigationMenuContentImpl](bits-ui-navigationmenucontentimpl.md) |
| 0.14 | 1 | [AvatarImage](bits-ui-avatarimage.md) |
| 0.15 | 1 | [ScrollAreaThumb](bits-ui-scrollareathumb.md) |
| 0.15 | 1 | [PopperLayer](bits-ui-popperlayer.md) |
| 0.16 | 1 | [PopperLayerInner](bits-ui-popperlayerinner.md) |
| 0.16 | 1 | [ScrollAreaCorner](bits-ui-scrollareacorner.md) |
| 0.16 | 3 | [DatePickerContent](bits-ui-datepickercontent.md), [DatePickerContentStatic](bits-ui-datepickercontentstatic.md), [FloatingLayerArrow](bits-ui-floatinglayerarrow.md) |
| 0.16 | 1 | [PopperContent](bits-ui-poppercontent.md) |
| 0.17 | 1 | [DialogContent](bits-ui-dialogcontent.md) |
| 0.17 | 1 | [AlertDialogContent](bits-ui-alertdialogcontent.md) |
| 0.17 | 3 | [MenuArrow](bits-ui-menuarrow.md), [PopoverArrow](bits-ui-popoverarrow.md), [TooltipArrow](bits-ui-tooltiparrow.md) |
| 0.18 | 1 | [NavigationMenuIndicator](bits-ui-navigationmenuindicator.md) |
| 0.18 | 1 | [NavigationMenuContent](bits-ui-navigationmenucontent.md) |
| 0.18 | 1 | [FocusScope](bits-ui-focusscope.md) |
| 0.19 | 1 | [ScrollAreaScrollbarVisible](bits-ui-scrollareascrollbarvisible.md) |
| 0.20 | 1 | [PopperLayerForceMount](bits-ui-popperlayerforcemount.md) |
| 0.20 | 1 | [DismissibleLayer](bits-ui-dismissiblelayer.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/link-preview/components/link-preview-content-static.svelte`
- Read on 2026-12-02
- Fingerprint `e5755a2b3233`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
