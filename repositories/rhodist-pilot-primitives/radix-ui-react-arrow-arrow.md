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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, width, height. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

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
