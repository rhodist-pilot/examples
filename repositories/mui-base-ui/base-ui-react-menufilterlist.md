---
name: MenuFilterList
repository: mui/base-ui
source: menu/filter-root/MenuFilterList.mjs
framework: React
written or installed: installed
author: MUI Team
score: 80.06
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - simple functions
  - style overrides
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# MenuFilterList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuFilterList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["MenuFilterList"]{1.0000, 1.0000, 1.0000, 0.0000, 0.8572, 0.7542, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 23 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 33.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 5.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FilterDropdownList"] --> c["MenuFilterList"]
```

## Similarity

```mermaid
quadrantChart
    title MenuFilterList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuFilterList: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuSubContent: [0.37, 0.34]
    DropdownMenuSubContent: [0.37, 0.36]
    MenubarSubContent: [0.37, 0.33]
    MenuSubContent: [0.37, 0.22]
    WaDropdown: [0.31, 0.39]
    SubMenuList: [0.28, 0.45]
    MenuList: [0.26, 0.64]
    Menu: [0.25, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuSubContent](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenusubcontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menus. Both can react to focus, take focus and be pressed, and have a menu that can show content. | Only this one can react to hover. Only ContextMenuSubContent can respond to keys and appear only sometimes. |
| [DropdownMenuSubContent](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenusubcontent.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menus. Both can react to focus, take focus and be pressed, and have a menu that can show content. | Only this one can react to hover. Only DropdownMenuSubContent can respond to keys and appear only sometimes. |
| [MenubarSubContent](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarsubcontent.md) | @radix-ui/react-menubar | React | 69.8 | Both are menus. Both can react to focus, take focus and be pressed, and have a menu that can show content. | Only this one can react to hover. Only MenubarSubContent can respond to keys and appear only sometimes. |
| [MenuSubContent](../rhodist-pilot-primitives/radix-ui-react-menu-menusubcontent.md) | @radix-ui/react-menu | React | 63.1 | Both are menus. Both can react to focus, take focus and be pressed, and have a menu that can show content. | Only this one can react to hover. Only MenuSubContent can respond to keys and appear only sometimes. |
| [WaDropdown](../rhodist-pilot-webawesome/awesome-me-webawesome-wadropdown.md) | @awesome.me/webawesome | Lit | 73.3 | Both are menus. Both can take focus and be pressed, and have a menu that can show content. | Only this one can react to focus and react to hover. Only WaDropdown has a menu that can run in a set direction, and has room for content in a menu. |
| [SubMenuList](../react-component-menu/rc-component-menu-submenulist.md) | @rc-component/menu | React | 76.8 | Both are menus. Both have a menu that can show content. | Only this one can react to focus, react to hover and take focus. Only SubMenuList has room for content in a menu. |
| [MenuList](base-ui-react-menulist.md) | @base-ui/react | React | 88.3 | Both are menus. Both can take focus, and have a menu that can show content. | Only this one can react to focus, react to hover and be pressed. Only MenuList has a menu that can run in a set direction and carry a label. |
| [Menu](../rhodist-pilot-known-components/fixture-feature-barrel-compound-menu.md) | @fixture/feature-barrel-compound | React | 80.9 | Both are menus. Both have a menu that can show content. | Only this one can react to focus, react to hover and take focus. Only Menu can appear only sometimes, has a menu that can carry a label, and has room for content in a menu. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
