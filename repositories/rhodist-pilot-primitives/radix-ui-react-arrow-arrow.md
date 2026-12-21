---
name: Arrow
repository: rhodist-pilot/primitives
source: packages/react/arrow/src/arrow.tsx
framework: React
written or installed: written
owner: none
score: 82.68
findings:
  - component description
  - edge case coverage
  - input documentation
  - null tolerance
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.1.17
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Arrow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Arrow
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Arrow"]{1.0000, 1.0000, 0.0714, 0.7000, 1.0000, 1.0000, 1.0000, 1.0000, 0.6667, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, width, height. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.svg"] --> c["Arrow"]
  c --> u0["PopperArrow"]
```

**Components built on Arrow**

- [PopperArrow](radix-ui-react-popper-popperarrow.md)

## Similarity

```mermaid
quadrantChart
    title Arrow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Arrow: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuArrow: [0.43, 0.30]
    DropdownMenuArrow: [0.43, 0.32]
    HoverCardArrow: [0.43, 0.21]
    MenuArrow: [0.43, 0.04]
    MenubarArrow: [0.43, 0.28]
    PopoverArrow: [0.43, 0.29]
    PopperArrow: [0.43, 0.21]
    TooltipArrow: [0.43, 0.26]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuArrow](radix-ui-react-context-menu-contextmenuarrow.md) | @radix-ui/react-context-menu | React | 70.7 | Both can appear only sometimes, have an icon that can show content and draw a picture, and have room for content in an icon. | This one is an icon and ContextMenuArrow is text. Only ContextMenuArrow has an icon in text. |
| [DropdownMenuArrow](radix-ui-react-dropdown-menu-dropdownmenuarrow.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both can appear only sometimes, have an icon that can show content and draw a picture, and have room for content in an icon. | This one is an icon and DropdownMenuArrow is text. Only DropdownMenuArrow has an icon in text. |
| [HoverCardArrow](radix-ui-react-hover-card-hovercardarrow.md) | @radix-ui/react-hover-card | React | 65.1 | Both can appear only sometimes, have an icon that can show content and draw a picture, and have room for content in an icon. | This one is an icon and HoverCardArrow is text. Only HoverCardArrow has an icon in text. |
| [MenuArrow](radix-ui-react-menu-menuarrow.md) | @radix-ui/react-menu | React | 54.8 | Both can appear only sometimes, have an icon that can show content and draw a picture, and have room for content in an icon. | This one is an icon and MenuArrow is text. Only MenuArrow has an icon in text. |
| [MenubarArrow](radix-ui-react-menubar-menubararrow.md) | @radix-ui/react-menubar | React | 69.8 | Both can appear only sometimes, have an icon that can show content and draw a picture, and have room for content in an icon. | This one is an icon and MenubarArrow is text. Only MenubarArrow has an icon in text. |
| [PopoverArrow](radix-ui-react-popover-popoverarrow.md) | @radix-ui/react-popover | React | 70.4 | Both can appear only sometimes, have an icon that can show content and draw a picture, and have room for content in an icon. | This one is an icon and PopoverArrow is text. Only PopoverArrow has an icon in text. |
| [PopperArrow](radix-ui-react-popper-popperarrow.md) | @radix-ui/react-popper | React | 65.5 | Both can appear only sometimes, have an icon that can show content and draw a picture, and have room for content in an icon. | This one is an icon and PopperArrow is text. Only PopperArrow has an icon in text. |
| [TooltipArrow](radix-ui-react-tooltip-tooltiparrow.md) | @radix-ui/react-tooltip | React | 68.3 | Both can appear only sometimes, have an icon that can show content and draw a picture, and have room for content in an icon. | This one is an icon and TooltipArrow is text. Only TooltipArrow has an icon in text. |
