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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 30 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: popper, sticky, hideWhenDetached, isStatic, enabled, children, ref, content. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 43 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: popper (slot), content (slot), focusScope (slot). Rename them to match. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 90.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 185.7 KB of code from outside its repository, mostly from runed, @floating-ui/core, @floating-ui/dom. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 12.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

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
