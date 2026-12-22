---
name: PopperLayerForceMount
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/utilities/popper-layer/popper-layer-force-mount.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 64.72
findings:
  - component description
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# PopperLayerForceMount

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PopperLayerForceMount
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["PopperLayerForceMount"]{1.0000, 0.5402, 0.3040, 0.0000, 0.7857, 1.0000, 1.0000, 0.2105, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 30 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: popper, sticky, hideWhenDetached, isStatic, enabled, children, ref, content. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input count.** The component takes 43 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: popper (slot), content (slot), focusScope (slot). _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 89956 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 185.7 KB of code from outside its repository, most of it from runed, @floating-ui/core, @floating-ui/dom. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11961 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["PopperLayerInner"] --> c["PopperLayerForceMount"]
  c --> u0["ContextMenuContent"]
  c --> u1["ContextMenuContentStatic"]
  c --> u2["DropdownMenuContent"]
  c --> u3["DropdownMenuContentStatic"]
  c --> u4["LinkPreviewContent"]
  c --> u5["LinkPreviewContentStatic"]
  c --> u6["MenuContent"]
  c --> u7["MenuContentStatic"]
  c --> u8["MenuSubContent"]
  c --> u9["MenuSubContentStatic"]
  c --> u10["6 more"]
```

**Components built on PopperLayerForceMount**

- [ContextMenuContent](bits-ui-contextmenucontent.md)
- [ContextMenuContentStatic](bits-ui-contextmenucontentstatic.md)
- [DropdownMenuContent](bits-ui-dropdownmenucontent.md)
- [DropdownMenuContentStatic](bits-ui-dropdownmenucontentstatic.md)
- [LinkPreviewContent](bits-ui-linkpreviewcontent.md)
- [LinkPreviewContentStatic](bits-ui-linkpreviewcontentstatic.md)
- [MenuContent](bits-ui-menucontent.md)
- [MenuContentStatic](bits-ui-menucontentstatic.md)
- [MenuSubContent](bits-ui-menusubcontent.md)
- [MenuSubContentStatic](bits-ui-menusubcontentstatic.md)

<details>
<summary>6 more</summary>

- [PopoverContent](bits-ui-popovercontent.md)
- [PopoverContentStatic](bits-ui-popovercontentstatic.md)
- [SelectContent](bits-ui-selectcontent.md)
- [SelectContentStatic](bits-ui-selectcontentstatic.md)
- [TooltipContent](bits-ui-tooltipcontent.md)
- [TooltipContentStatic](bits-ui-tooltipcontentstatic.md)

</details>

## Similarity

```mermaid
quadrantChart
    title PopperLayerForceMount
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PopperLayerForceMount: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion: [0.36, 0.46]
    AccordionContent: [0.36, 0.55]
    AccordionItem: [0.36, 0.57]
    AlertDialogContent: [0.36, 0.48]
    AlertDialogOverlay: [0.36, 0.64]
    AnchorAdapter: [0.36, 0.62]
    AnimatedNavigationItem: [0.36, 0.67]
    AnimatedNavigationItemLayout: [0.36, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accordion](bits-ui-accordion.md) | bits-ui | Svelte | 62.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AccordionContent](bits-ui-accordioncontent.md) | bits-ui | Svelte | 67.8 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AccordionItem](bits-ui-accordionitem.md) | bits-ui | Svelte | 68.7 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogContent](bits-ui-alertdialogcontent.md) | bits-ui | Svelte | 63.6 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogOverlay](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogoverlay.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnchorAdapter](../rhodist-pilot-naive-ui/naive-ui-anchoradapter.md) | naive-ui | Vue | 72.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedNavigationItem](../compose-material3/material3-animatednavigationitem.md) | material3 | Jetpack Compose | 75.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedNavigationItemLayout](../compose-material3/material3-animatednavigationitemlayout.md) | material3 | Jetpack Compose | 65.4 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
