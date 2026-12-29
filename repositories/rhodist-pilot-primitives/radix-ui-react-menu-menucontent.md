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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: onEntryFocus, onEscapeKeyDown, onPointerDownOutside, onFocusOutside, onInteractOutside, \_\_scopeMenu. Say what each one controls, which values it accepts and its default. _Effort: small._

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
