---
name: MenuContent
repository: rhodist-pilot/primitives
source: packages/react/menu/src/menu.tsx
framework: React
written or installed: written
owner: none
score: 61.79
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
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MenuContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MenuContent"]{1.0000, 1.0000, 0.8333, 0.1667, 0.0000, 0.5000, 0.5667, 1.0000, 0.1111, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onEntryFocus, onEscapeKeyDown, onPointerDownOutside, onFocusOutside, onInteractOutside, \_\_scopeMenu. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 17 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 133.1 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, tslib. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 36253 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 31. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1082 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DismissableLayer"] --> c["MenuContent"]
  p1["FocusScope"] --> c
  p2["FocusScopeBranchProvider"] --> c
  p3["MenuContentImpl"] --> c
  p4["MenuRootContentModal"] --> c
  p5["MenuRootContentNonModal"] --> c
  p6["PopperPrimitive.Content"] --> c
  p7["Presence"] --> c
  p8["RovingFocusGroup.Root"] --> c
  p9["ScrollLockWrapper"] --> c
  c --> u0["ContextMenuContent"]
  c --> u1["DropdownMenuContent"]
  c --> u2["MenubarContent"]
```

**Components built on MenuContent**

- [ContextMenuContent](radix-ui-react-context-menu-contextmenucontent.md)
- [DropdownMenuContent](radix-ui-react-dropdown-menu-dropdownmenucontent.md)
- [MenubarContent](radix-ui-react-menubar-menubarcontent.md)

## Similarity

```mermaid
quadrantChart
    title MenuContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuContent: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuContent: [0.31, 0.65]
    ContextMenuSubContent: [0.31, 0.65]
    DropdownMenuContent: [0.31, 0.72]
    DropdownMenuSubContent: [0.31, 0.67]
    MenubarContent: [0.31, 0.75]
    MenubarSubContent: [0.31, 0.63]
    MenuSubContent: [0.31, 0.52]
    RovingFocusGroupItem: [0.28, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuContent](radix-ui-react-context-menu-contextmenucontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both can react to focus, respond to keys and take focus, and have a menu that can show content. | Not found in either: what it is for. |
| [ContextMenuSubContent](radix-ui-react-context-menu-contextmenusubcontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both can react to focus, respond to keys and take focus, and have a menu that can show content. | Not found in this one: what it is for. |
| [DropdownMenuContent](radix-ui-react-dropdown-menu-dropdownmenucontent.md) | @radix-ui/react-dropdown-menu | React | 75.0 | Both can react to focus, respond to keys and take focus, and have a menu that can show content. | Not found in either: what it is for. |
| [DropdownMenuSubContent](radix-ui-react-dropdown-menu-dropdownmenusubcontent.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both can react to focus, respond to keys and take focus, and have a menu that can show content. | Not found in this one: what it is for. |
| [MenubarContent](radix-ui-react-menubar-menubarcontent.md) | @radix-ui/react-menubar | React | 77.0 | Both can react to focus, respond to keys and take focus, and have a menu that can show content. | Not found in either: what it is for. |
| [MenubarSubContent](radix-ui-react-menubar-menubarsubcontent.md) | @radix-ui/react-menubar | React | 69.8 | Both can react to focus, respond to keys and take focus, and have a menu that can show content. | Not found in this one: what it is for. |
| [MenuSubContent](radix-ui-react-menu-menusubcontent.md) | @radix-ui/react-menu | React | 63.1 | Both can react to focus, respond to keys and take focus, and have a menu that can show content. | Not found in this one: what it is for. |
| [RovingFocusGroupItem](radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both can react to focus, respond to keys, take focus and be pressed. | Only this one has a menu that can show content. Only RovingFocusGroupItem has room for content in text. Not found in either: what it is for. |
