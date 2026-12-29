---
name: PopperArrow
repository: rhodist-pilot/primitives
source: packages/react/popper/src/popper.tsx
framework: React
written or installed: written
owner: none
score: 65.46
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# PopperArrow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PopperArrow
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["PopperArrow"]{1.0000, 0.8000, 0.0714, 0.4000, 0.5000, 0.8875, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopePopper. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 17 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 390 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ArrowPrimitive.Root"] --> c["PopperArrow"]
  c --> u0["HoverCardArrow"]
  c --> u1["MenuArrow"]
  c --> u2["PopoverArrow"]
  c --> u3["SelectArrow"]
  c --> u4["TooltipArrow"]
```

**Components built on PopperArrow**

- [HoverCardArrow](radix-ui-react-hover-card-hovercardarrow.md)
- [MenuArrow](radix-ui-react-menu-menuarrow.md)
- [PopoverArrow](radix-ui-react-popover-popoverarrow.md)
- [SelectArrow](radix-ui-react-select-selectarrow.md)
- [TooltipArrow](radix-ui-react-tooltip-tooltiparrow.md)

## Similarity

```mermaid
quadrantChart
    title PopperArrow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PopperArrow: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuArrow: [0.67, 0.59]
    DropdownMenuArrow: [0.67, 0.61]
    HoverCardArrow: [0.67, 0.49]
    MenuArrow: [0.67, 0.32]
    MenubarArrow: [0.67, 0.57]
    PopoverArrow: [0.67, 0.58]
    TooltipArrow: [0.67, 0.55]
    SelectArrow: [0.50, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuArrow](radix-ui-react-context-menu-contextmenuarrow.md) | @radix-ui/react-context-menu | React | 70.7 | Both are text. Both can appear only sometimes, and have room for content in an icon, an icon in text and text. | — |
| [DropdownMenuArrow](radix-ui-react-dropdown-menu-dropdownmenuarrow.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are text. Both can appear only sometimes, and have room for content in an icon, an icon in text and text. | — |
| [HoverCardArrow](radix-ui-react-hover-card-hovercardarrow.md) | @radix-ui/react-hover-card | React | 65.1 | Both are text. Both can appear only sometimes, and have room for content in an icon, an icon in text and text. | — |
| [MenuArrow](radix-ui-react-menu-menuarrow.md) | @radix-ui/react-menu | React | 54.8 | Both are text. Both can appear only sometimes, and have room for content in an icon, an icon in text and text. | — |
| [MenubarArrow](radix-ui-react-menubar-menubararrow.md) | @radix-ui/react-menubar | React | 69.8 | Both are text. Both can appear only sometimes, and have room for content in an icon, an icon in text and text. | — |
| [PopoverArrow](radix-ui-react-popover-popoverarrow.md) | @radix-ui/react-popover | React | 70.4 | Both are text. Both can appear only sometimes, and have room for content in an icon, an icon in text and text. | — |
| [TooltipArrow](radix-ui-react-tooltip-tooltiparrow.md) | @radix-ui/react-tooltip | React | 68.3 | Both are text. Both can appear only sometimes, and have room for content in an icon, an icon in text and text. | — |
| [SelectArrow](radix-ui-react-select-selectarrow.md) | @radix-ui/react-select | React | 66.5 | Both are text. Both can appear only sometimes, and have room for content in an icon, an icon in text and text. | Only SelectArrow can appear elsewhere on the page. |
