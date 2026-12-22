---
name: Announce
repository: rhodist-pilot/primitives
source: packages/react/announce/src/announce.tsx
framework: React
written or installed: written
owner: none
score: 78.22
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - input defaults
  - null tolerance
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Announce

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Announce
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Announce"]{1.0000, 0.8333, 0.3571, 0.4000, 1.0000, 1.0000, 1.0000, 1.0000, 0.4000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.div"] --> c["Announce"]
  p1["React.Fragment"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Announce
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Announce: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxOptions: [0.55, 0.39]
    ContextMenuPortal: [0.55, 0.33]
    DndContext: [0.55, 0.20]
    DragOverlay: [0.55, 0.25]
    DropdownMenuPortal: [0.55, 0.35]
    EdgeText: [0.55, 0.30]
    HoverCardPortal: [0.55, 0.33]
    MenubarPortal: [0.55, 0.32]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxOptions](../rhodist-pilot-headlessui/headlessui-react-comboboxoptions.md) | @headlessui/react | React | 71.6 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [ContextMenuPortal](radix-ui-react-context-menu-contextmenuportal.md) | @radix-ui/react-context-menu | React | 68.2 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [DndContext](../clauderic-dnd-kit/dnd-kit-core-dndcontext.md) | @dnd-kit/core | React | 60.0 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [DragOverlay](../clauderic-dnd-kit/dnd-kit-core-dragoverlay.md) | @dnd-kit/core | React | 63.2 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [DropdownMenuPortal](radix-ui-react-dropdown-menu-dropdownmenuportal.md) | @radix-ui/react-dropdown-menu | React | 69.4 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [EdgeText](../xyflow-xyflow/xyflow-react-edgetext.md) | @xyflow/react | React | 66.4 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [HoverCardPortal](radix-ui-react-hover-card-hovercardportal.md) | @radix-ui/react-hover-card | React | 67.9 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [MenubarPortal](radix-ui-react-menubar-menubarportal.md) | @radix-ui/react-menubar | React | 67.3 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
