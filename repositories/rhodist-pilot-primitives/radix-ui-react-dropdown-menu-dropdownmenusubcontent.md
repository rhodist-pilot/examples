---
name: DropdownMenuSubContent
repository: rhodist-pilot/primitives
source: packages/react/dropdown-menu/src/dropdown-menu.tsx
framework: React
written or installed: written
owner: none
score: 71.89
findings:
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
component version: 2.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# DropdownMenuSubContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownMenuSubContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DropdownMenuSubContent"]{1.0000, 0.8000, 0.0714, 0.7000, 0.7143, 0.9467, 1.0000, 0.0000, 0.7500, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeDropdownMenu. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 133.1 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, tslib. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **File size.** The component is 402 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `dropdown-menu.tsx:207`: Using a spread operator here creates a new object unnecessarily.
  - `dropdown-menu.tsx:463`: Using a spread operator here creates a new object unnecessarily.

### Impact

```mermaid
flowchart LR
  p0["MenuPrimitive.SubContent"] --> c["DropdownMenuSubContent"]
```

## Similarity

```mermaid
quadrantChart
    title DropdownMenuSubContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownMenuSubContent: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuSubContent: [0.47, 0.48]
    MenubarSubContent: [0.47, 0.46]
    MenuSubContent: [0.47, 0.35]
    MenuFilterList: [0.37, 0.64]
    ContextMenuContent: [0.31, 0.48]
    DropdownMenuContent: [0.31, 0.55]
    MenubarContent: [0.31, 0.59]
    MenuContent: [0.31, 0.33]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuSubContent](radix-ui-react-context-menu-contextmenusubcontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menus. Both can react to focus, respond to keys and take focus, and have a menu that can show content. | — |
| [MenubarSubContent](radix-ui-react-menubar-menubarsubcontent.md) | @radix-ui/react-menubar | React | 69.8 | Both are menus. Both can react to focus, respond to keys and take focus, and have a menu that can show content. | — |
| [MenuSubContent](radix-ui-react-menu-menusubcontent.md) | @radix-ui/react-menu | React | 63.1 | Both are menus. Both can react to focus, respond to keys and take focus, and have a menu that can show content. | — |
| [MenuFilterList](../mui-base-ui/base-ui-react-menufilterlist.md) | @base-ui/react | React | 80.1 | Both are menus. Both can react to focus, take focus and be pressed, and have a menu that can show content. | Only this one can respond to keys and appear only sometimes. Only MenuFilterList can react to hover. |
| [ContextMenuContent](radix-ui-react-context-menu-contextmenucontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both can react to focus, respond to keys and take focus, and have a menu that can show content. | Not found in ContextMenuContent: what it is for. |
| [DropdownMenuContent](radix-ui-react-dropdown-menu-dropdownmenucontent.md) | @radix-ui/react-dropdown-menu | React | 75.0 | Both can react to focus, respond to keys and take focus, and have a menu that can show content. | Not found in DropdownMenuContent: what it is for. |
| [MenubarContent](radix-ui-react-menubar-menubarcontent.md) | @radix-ui/react-menubar | React | 77.0 | Both can react to focus, respond to keys and take focus, and have a menu that can show content. | Not found in MenubarContent: what it is for. |
| [MenuContent](radix-ui-react-menu-menucontent.md) | @radix-ui/react-menu | React | 61.8 | Both can react to focus, respond to keys and take focus, and have a menu that can show content. | Not found in MenuContent: what it is for. |
