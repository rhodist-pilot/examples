---
name: TooltipArrow
repository: rhodist-pilot/primitives
source: packages/react/tooltip/src/tooltip.tsx
framework: React
written or installed: written
owner: none
score: 68.33
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.4.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TooltipArrow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TooltipArrow
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TooltipArrow"]{1.0000, 0.8000, 0.0714, 0.7000, 0.5000, 0.8658, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeTooltip. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 20134 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **File size.** The component is 633 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `tooltip.tsx:588`: Using a spread operator here creates a new object unnecessarily.

### Impact

```mermaid
flowchart LR
  p0["PopperPrimitive.Arrow"] --> c["TooltipArrow"]
```

## Similarity

```mermaid
quadrantChart
    title TooltipArrow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TooltipArrow: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuArrow: [0.67, 0.54]
    DropdownMenuArrow: [0.67, 0.56]
    HoverCardArrow: [0.67, 0.45]
    MenuArrow: [0.67, 0.28]
    MenubarArrow: [0.67, 0.52]
    PopoverArrow: [0.67, 0.53]
    PopperArrow: [0.67, 0.45]
    SelectArrow: [0.50, 0.47]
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
| [PopperArrow](radix-ui-react-popper-popperarrow.md) | @radix-ui/react-popper | React | 65.5 | Both are text. Both can appear only sometimes, and have room for content in an icon, an icon in text and text. | — |
| [SelectArrow](radix-ui-react-select-selectarrow.md) | @radix-ui/react-select | React | 66.5 | Both are text. Both can appear only sometimes, and have room for content in an icon, an icon in text and text. | Only SelectArrow can appear elsewhere on the page. |
