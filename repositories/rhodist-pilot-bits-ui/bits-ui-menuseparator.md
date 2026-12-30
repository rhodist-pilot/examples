---
name: MenuSeparator
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/menu/components/menu-separator.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 60.91
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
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
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["MenuSeparator"]{0.6667, 1.0000, 0.3750, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, id, child, children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: ref, id, child, children. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title MenuSeparator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuSeparator · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Divider: [0.44, 0.88]
    ContextMenuSeparator: [0.42, 0.66]
    DropdownMenuSeparator: [0.42, 0.68]
    Menu.Separator: [0.42, 0.69]
    MenubarSeparator: [0.42, 0.65]
    MenuSeparator · radix-ui/react-menu: [0.42, 0.50]
    Separator: [0.42, 0.89]
    ToolbarSeparator: [0.42, 0.82]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Divider](../rhodist-pilot-spark-web/spark-ui-components-divider.md) | @spark-ui/components | React | 83.9 | Both are separators. Both have a separator that can show content, and have room for content. | Only this one can appear only sometimes, and has room for content in a separator. Only Divider has a separator that can run in a set direction. |
| [ContextMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuseparator.md) | @radix-ui/react-context-menu | React | 70.7 | Both are separators. Both have a separator that can show content. | Only this one can appear only sometimes, and has room for content in a separator and room for content. Only ContextMenuSeparator has a separator that can run in a set direction. |
| [DropdownMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuseparator.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are separators. Both have a separator that can show content. | Only this one can appear only sometimes, and has room for content in a separator and room for content. Only DropdownMenuSeparator has a separator that can run in a set direction. |
| [Menu.Separator](../rhodist-pilot-spark-web/spark-ui-components-menu-separator.md) | @spark-ui/components | React | 72.4 | Both are separators. Both have a separator that can show content. | Only this one can appear only sometimes, and has room for content in a separator and room for content. Only Menu.Separator has a separator that can run in a set direction. |
| [MenubarSeparator](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarseparator.md) | @radix-ui/react-menubar | React | 69.8 | Both are separators. Both have a separator that can show content. | Only this one can appear only sometimes, and has room for content in a separator and room for content. Only MenubarSeparator has a separator that can run in a set direction. |
| [MenuSeparator · @radix-ui/react-menu](../rhodist-pilot-primitives/radix-ui-react-menu-menuseparator.md) | @radix-ui/react-menu | React | 60.7 | Both are separators. Both have a separator that can show content. | Only this one can appear only sometimes, and has room for content in a separator and room for content. Only MenuSeparator · @radix-ui/react-menu has a separator that can run in a set direction. |
| [Separator](../mui-base-ui/base-ui-react-separator.md) | @base-ui/react | React | 84.3 | Both are separators. Both have a separator that can show content. | Only this one can appear only sometimes, and has room for content in a separator and room for content. Only Separator has a separator that can run in a set direction. |
| [ToolbarSeparator](../mui-base-ui/base-ui-react-toolbarseparator.md) | @base-ui/react | React | 80.3 | Both are separators. Both have a separator that can show content. | Only this one can appear only sometimes, and has room for content in a separator and room for content. Only ToolbarSeparator has a separator that can run in a set direction. |
