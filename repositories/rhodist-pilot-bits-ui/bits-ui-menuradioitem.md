---
name: MenuRadioItem
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/menu/components/menu-radio-item.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 72.73
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# MenuRadioItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuRadioItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["MenuRadioItem"]{1.0000, 1.0000, 0.7755, 0.2302, 0.0000, 0.7857, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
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
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: children, child, ref, id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.2 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title MenuRadioItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuRadioItem · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuRadioItem · base-ui/react: [0.44, 0.73]
    Menu.RadioItem: [0.41, 0.66]
    ContextMenuRadioItem: [0.28, 0.47]
    DropdownMenuRadioItem: [0.28, 0.49]
    MenubarRadioItem: [0.28, 0.45]
    MenuRadioItem · radix-ui/react-menu: [0.28, 0.34]
    Monthrange: [0.17, 0.27]
    A11yMenu: [0.14, 0.28]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuRadioItem · @base-ui/react](../mui-base-ui/base-ui-react-menuradioitem.md) | @base-ui/react | React | 86.8 | Both are menu radio buttons. Both have a menu radio button that can be on or off, be pressed and show content. | Only this one has a menu radio button that can be disabled, react to focus and take focus. |
| [Menu.RadioItem](../rhodist-pilot-spark-web/spark-ui-components-menu-radioitem.md) | @spark-ui/components | React | 82.2 | Both are menu radio buttons. Both have a menu radio button that can be on or off, be pressed and show content. | Only this one has a menu radio button that can be disabled, react to focus and take focus. Only Menu.RadioItem has text that can be hidden and show content. |
| [ContextMenuRadioItem](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuradioitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu radio buttons. Both can react to focus, react to hover and respond to keys, and have a menu radio button that can show content. | Only this one has a menu radio button that can be disabled, react to focus and take focus. Only ContextMenuRadioItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [DropdownMenuRadioItem](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuradioitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu radio buttons. Both can react to focus, react to hover and respond to keys, and have a menu radio button that can show content. | Only this one has a menu radio button that can be disabled, react to focus and take focus. Only DropdownMenuRadioItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [MenubarRadioItem](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarradioitem.md) | @radix-ui/react-menubar | React | 69.8 | Both are menu radio buttons. Both can react to focus, react to hover and respond to keys, and have a menu radio button that can show content. | Only this one has a menu radio button that can be disabled, react to focus and take focus. Only MenubarRadioItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [MenuRadioItem · @radix-ui/react-menu](../rhodist-pilot-primitives/radix-ui-react-menu-menuradioitem.md) | @radix-ui/react-menu | React | 62.9 | Both are menu radio buttons. Both can react to focus, react to hover and respond to keys, and have a menu radio button that can show content. | Only this one has a menu radio button that can be disabled, react to focus and take focus. Only MenuRadioItem · @radix-ui/react-menu has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [Monthrange](../rhodist-pilot-naive-ui/naive-ui-monthrange.md) | naive-ui | Vue | 58.9 | Both can react to focus, react to hover, respond to keys and take focus. | Only this one has a menu radio button that can be disabled and be on or off. Only Monthrange can scroll and be hidden. Not found in Monthrange: what it is for. |
| [A11yMenu](../rhodist-pilot-spark-web/spark-a11ymenu.md) | spark | React | 59.7 | Both can react to focus, and have a menu radio button that can be on or off, be pressed and show content. | This one is a menu radio button and A11yMenu is a region. Only this one has a menu radio button that can be disabled and react to hover, and has room for content in a menu radio button. Only A11yMenu has a menu checkbox that can be on or off, be pressed and show content. |
