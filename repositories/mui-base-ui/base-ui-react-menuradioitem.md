---
name: MenuRadioItem
repository: mui/base-ui
source: menu/radio-item/MenuRadioItem.mjs
framework: React
written or installed: installed
author: MUI Team
score: 86.79
findings:
  - composed content
  - controlled uncontrolled support
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# MenuRadioItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuRadioItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MenuRadioItem"]{1.0000, 1.0000, 0.7500, 0.9429, 0.8572, 0.9167, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 9 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 35.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `MenuRadioItem.mjs:19`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `MenuRadioItem.mjs:20`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `MenuRadioItem.mjs:27`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Documentation

- **Input documentation.** Undocumented inputs: id. Say what each one controls, which values it accepts and its default. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["MenuRadioItemContext.Provider"] --> c["MenuRadioItem"]
  p1["MenuRadioItemPlain"] --> c
  c --> u0["Menu.RadioItem"]
```

**Components built on MenuRadioItem**

- [Menu.RadioItem](../rhodist-pilot-spark-web/spark-ui-components-menu-radioitem.md)

## Similarity

```mermaid
quadrantChart
    title MenuRadioItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuRadioItem · base-ui/react: [0.93, 0.50] radius: 8, color: #1a7f37
    Menu.RadioItem: [0.69, 0.42]
    MenuRadioItem · bits-ui: [0.44, 0.27]
    ContextMenuRadioItem: [0.22, 0.23]
    DropdownMenuRadioItem: [0.22, 0.25]
    MenubarRadioItem: [0.22, 0.22]
    MenuRadioItem · radix-ui/react-menu: [0.22, 0.10]
    A11yMenu: [0.11, 0.05]
    Switch: [0.11, 0.03]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Menu.RadioItem](../rhodist-pilot-spark-web/spark-ui-components-menu-radioitem.md) | @spark-ui/components | React | 82.2 | Both are menu radio buttons. Both have a menu radio button that can be on or off, be pressed and show content. | Only Menu.RadioItem has text that can be hidden and show content. |
| [MenuRadioItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-menuradioitem.md) | bits-ui | Svelte | 72.7 | Both are menu radio buttons. Both have a menu radio button that can be on or off, be pressed and show content. | Only MenuRadioItem · bits-ui has a menu radio button that can be disabled, react to focus and take focus. |
| [ContextMenuRadioItem](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuradioitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu radio buttons. Both can be pressed and appear only sometimes, and have a menu radio button that can show content. | Only this one has a menu radio button that can be on or off and be pressed. Only ContextMenuRadioItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [DropdownMenuRadioItem](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuradioitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu radio buttons. Both can be pressed and appear only sometimes, and have a menu radio button that can show content. | Only this one has a menu radio button that can be on or off and be pressed. Only DropdownMenuRadioItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [MenubarRadioItem](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarradioitem.md) | @radix-ui/react-menubar | React | 69.8 | Both are menu radio buttons. Both can be pressed and appear only sometimes, and have a menu radio button that can show content. | Only this one has a menu radio button that can be on or off and be pressed. Only MenubarRadioItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [MenuRadioItem · @radix-ui/react-menu](../rhodist-pilot-primitives/radix-ui-react-menu-menuradioitem.md) | @radix-ui/react-menu | React | 62.9 | Both are menu radio buttons. Both can be pressed and appear only sometimes, and have a menu radio button that can show content. | Only this one has a menu radio button that can be on or off and be pressed. Only MenuRadioItem · @radix-ui/react-menu has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [A11yMenu](../rhodist-pilot-spark-web/spark-a11ymenu.md) | spark | React | 59.7 | Both have a menu radio button that can be on or off, be pressed and show content. | This one is a menu radio button and A11yMenu is a region. Only A11yMenu has a menu checkbox that can be on or off, be pressed and show content. |
| [Switch](../rhodist-pilot-acme-design-system/acme-react-switch.md) | @acme/react | React | 51.2 | Both can be on or off, be pressed, appear only sometimes and show content. | This one is a menu radio button and Switch is a switch. Only this one has a menu radio button that can show content. Only Switch has text that can show content, and has text in a switch. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
