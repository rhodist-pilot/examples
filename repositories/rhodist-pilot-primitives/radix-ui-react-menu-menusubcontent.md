---
name: MenuSubContent
repository: rhodist-pilot/primitives
source: packages/react/menu/src/menu.tsx
framework: React
written or installed: written
owner: none
score: 63.11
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
rhodist version: source-253f0ffe9790
---

# MenuSubContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuSubContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MenuSubContent"]{1.0000, 1.0000, 0.8750, 0.1786, 0.0000, 0.5000, 0.5667, 1.0000, 0.2500, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: onEscapeKeyDown, onPointerDownOutside, onFocusOutside, onInteractOutside, \_\_scopeMenu. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 17 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 133.1 KB of code from outside its repository, mostly from @floating-ui/core, @floating-ui/dom, tslib. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 36.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 31 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1082 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DismissableLayer"] --> c["MenuSubContent"]
  p1["FocusScope"] --> c
  p2["FocusScopeBranchProvider"] --> c
  p3["MenuContentImpl"] --> c
  p4["PopperPrimitive.Content"] --> c
  p5["Presence"] --> c
  p6["RovingFocusGroup.Root"] --> c
  p7["ScrollLockWrapper"] --> c
  c --> u0["ContextMenuSubContent"]
  c --> u1["DropdownMenuSubContent"]
  c --> u2["MenubarSubContent"]
```

**Components built on MenuSubContent**

- [ContextMenuSubContent](radix-ui-react-context-menu-contextmenusubcontent.md)
- [DropdownMenuSubContent](radix-ui-react-dropdown-menu-dropdownmenusubcontent.md)
- [MenubarSubContent](radix-ui-react-menubar-menubarsubcontent.md)

## Similarity

```mermaid
quadrantChart
    title MenuSubContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuSubContent: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuSubContent: [0.47, 0.63]
    DropdownMenuSubContent: [0.47, 0.65]
    MenubarSubContent: [0.47, 0.61]
    MenuFilterList: [0.37, 0.78]
    ContextMenuContent: [0.31, 0.63]
    DropdownMenuContent: [0.31, 0.70]
    MenubarContent: [0.31, 0.73]
    MenuContent: [0.31, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuSubContent](radix-ui-react-context-menu-contextmenusubcontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menus. Both can react to focus, respond to keys and take focus, and have a menu that can show content. | — |
| [DropdownMenuSubContent](radix-ui-react-dropdown-menu-dropdownmenusubcontent.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menus. Both can react to focus, respond to keys and take focus, and have a menu that can show content. | — |
| [MenubarSubContent](radix-ui-react-menubar-menubarsubcontent.md) | @radix-ui/react-menubar | React | 69.8 | Both are menus. Both can react to focus, respond to keys and take focus, and have a menu that can show content. | — |
| [MenuFilterList](../mui-base-ui/base-ui-react-menufilterlist.md) | @base-ui/react | React | 80.1 | Both are menus. Both can react to focus, take focus and be pressed, and have a menu that can show content. | Only this one can respond to keys and appear only sometimes. Only MenuFilterList can react to hover. |
| [ContextMenuContent](radix-ui-react-context-menu-contextmenucontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both can react to focus, respond to keys and take focus, and have a menu that can show content. | Not found in ContextMenuContent: what it is for. |
| [DropdownMenuContent](radix-ui-react-dropdown-menu-dropdownmenucontent.md) | @radix-ui/react-dropdown-menu | React | 75.0 | Both can react to focus, respond to keys and take focus, and have a menu that can show content. | Not found in DropdownMenuContent: what it is for. |
| [MenubarContent](radix-ui-react-menubar-menubarcontent.md) | @radix-ui/react-menubar | React | 77.0 | Both can react to focus, respond to keys and take focus, and have a menu that can show content. | Not found in MenubarContent: what it is for. |
| [MenuContent](radix-ui-react-menu-menucontent.md) | @radix-ui/react-menu | React | 61.8 | Both can react to focus, respond to keys and take focus, and have a menu that can show content. | Not found in MenuContent: what it is for. |
