---
name: MenuSeparator
repository: rhodist-pilot/primitives
source: packages/react/menu/src/menu.tsx
framework: React
written or installed: written
owner: none
score: 60.69
findings:
  - component description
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
very similar components:
  - ContextMenuSeparator
  - Divider
  - DropdownMenuSeparator
  - Menu.Separator
  - MenubarSeparator
  - Separator
  - ToolbarSeparator
component version: 2.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# MenuSeparator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuSeparator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MenuSeparator"]{1.0000, 1.0000, 0.8000, 0.0714, 0.0000, 0.5000, 0.5667, 1.0000, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeMenu. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 17 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 36.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 31 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1082 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.div"] --> c["MenuSeparator"]
  c --> u0["ContextMenuSeparator"]
  c --> u1["DropdownMenuSeparator"]
  c --> u2["MenubarSeparator"]
```

**Components built on MenuSeparator**

- [ContextMenuSeparator](radix-ui-react-context-menu-contextmenuseparator.md)
- [DropdownMenuSeparator](radix-ui-react-dropdown-menu-dropdownmenuseparator.md)
- [MenubarSeparator](radix-ui-react-menubar-menubarseparator.md)

## Similarity

```mermaid
quadrantChart
    title MenuSeparator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuSeparator: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuSeparator: [0.86, 0.67]
    DropdownMenuSeparator: [0.86, 0.69]
    Menu.Separator: [0.86, 0.70]
    MenubarSeparator: [0.86, 0.65]
    Separator: [0.86, 0.89]
    ToolbarSeparator: [0.86, 0.83]
    Divider: [0.83, 0.89]
    WaDivider: [0.61, 0.82]
```

The most similar is ContextMenuSeparator. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuSeparator](radix-ui-react-context-menu-contextmenuseparator.md) | @radix-ui/react-context-menu | React | 70.7 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [DropdownMenuSeparator](radix-ui-react-dropdown-menu-dropdownmenuseparator.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [Menu.Separator](../rhodist-pilot-spark-web/spark-ui-components-menu-separator.md) | @spark-ui/components | React | 72.4 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [MenubarSeparator](radix-ui-react-menubar-menubarseparator.md) | @radix-ui/react-menubar | React | 69.8 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [Separator](../mui-base-ui/base-ui-react-separator.md) | @base-ui/react | React | 84.3 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [ToolbarSeparator](../mui-base-ui/base-ui-react-toolbarseparator.md) | @base-ui/react | React | 80.3 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [Divider](../rhodist-pilot-spark-web/spark-ui-components-divider.md) | @spark-ui/components | React | 83.9 | Both are separators. Both have a separator that can show content and run in a set direction. | Only Divider has room for content. |
| [WaDivider](../rhodist-pilot-webawesome/awesome-me-webawesome-wadivider.md) | @awesome.me/webawesome | Lit | 80.2 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has a separator that can show content. Only WaDivider has room for content in a separator. |
