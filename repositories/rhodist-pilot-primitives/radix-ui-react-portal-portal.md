---
name: Portal
repository: rhodist-pilot/primitives
source: packages/react/portal/src/portal.tsx
framework: React
written or installed: written
owner: none
score: 79.53
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - input defaults
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.2.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Portal

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Portal
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Portal"]{1.0000, 0.8000, 0.3571, 0.4000, 1.0000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.div"] --> c["Portal"]
  c --> u0["DialogPortal"]
  c --> u1["HoverCardPortal"]
  c --> u2["MenuPortal"]
  c --> u3["PopoverPortal"]
  c --> u4["SelectPortal"]
  c --> u5["Toast"]
  c --> u6["TooltipPortal"]
```

**Components built on Portal**

- [DialogPortal](radix-ui-react-dialog-dialogportal.md)
- [HoverCardPortal](radix-ui-react-hover-card-hovercardportal.md)
- [MenuPortal](radix-ui-react-menu-menuportal.md)
- [PopoverPortal](radix-ui-react-popover-popoverportal.md)
- [SelectPortal](radix-ui-react-select-selectportal.md)
- [Toast](radix-ui-react-toast-toast.md)
- [TooltipPortal](radix-ui-react-tooltip-tooltipportal.md)

## Similarity

```mermaid
quadrantChart
    title Portal
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Portal: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogPortal: [0.55, 0.35]
    Announce: [0.55, 0.48]
    ComboboxOptions: [0.55, 0.37]
    ContextMenuPortal: [0.55, 0.31]
    CursorHandle: [0.55, 0.42]
    DialogPortal: [0.55, 0.36]
    DndContext: [0.55, 0.17]
    DragOverlay: [0.55, 0.23]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogPortal](radix-ui-react-alert-dialog-alertdialogportal.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [Announce](radix-ui-react-announce-announce.md) | @radix-ui/react-announce | React | 78.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Announce: what it is for. |
| [ComboboxOptions](../rhodist-pilot-headlessui/headlessui-react-comboboxoptions.md) | @headlessui/react | React | 71.6 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in ComboboxOptions: what it is for. |
| [ContextMenuPortal](radix-ui-react-context-menu-contextmenuportal.md) | @radix-ui/react-context-menu | React | 68.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in ContextMenuPortal: what it is for. |
| [CursorHandle](../compose-foundation/foundation-cursorhandle.md) | foundation | Jetpack Compose | 74.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [DialogPortal](radix-ui-react-dialog-dialogportal.md) | @radix-ui/react-dialog | React | 71.0 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [DndContext](../clauderic-dnd-kit/dnd-kit-core-dndcontext.md) | @dnd-kit/core | React | 60.0 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in DndContext: what it is for. |
| [DragOverlay](../clauderic-dnd-kit/dnd-kit-core-dragoverlay.md) | @dnd-kit/core | React | 63.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in DragOverlay: what it is for. |
