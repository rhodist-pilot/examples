---
name: MenuList
repository: mui/base-ui
source: menu/list/MenuList.mjs
framework: React
written or installed: installed
author: MUI Team
score: 88.29
findings:
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# MenuList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MenuList"]{1.0000, 1.0000, 0.8000, 1.0000, 0.8572, 0.9167, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `MenuList.mjs:13`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `MenuList.mjs:14`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `MenuList.mjs:15`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  p0["List"] --> c["MenuList"]
```

## Similarity

```mermaid
quadrantChart
    title MenuList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuList: [0.93, 0.50] radius: 8, color: #1a7f37
    WaDropdown: [0.59, 0.25]
    MenuItems: [0.53, 0.43]
    Menu · fixture/feature-barrel-compound: [0.48, 0.38]
    Menu · rc-component/menu: [0.40, 0.25]
    SubMenuList: [0.34, 0.31]
    DropdownMenu: [0.29, 0.15]
    MenuFilterList: [0.26, 0.36]
    ContextMenuSubContent: [0.26, 0.21]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaDropdown](../rhodist-pilot-webawesome/awesome-me-webawesome-wadropdown.md) | @awesome.me/webawesome | Lit | 73.3 | Both are menus. Both have a menu that can run in a set direction, take focus and show content. | Only this one has a menu that can carry a label. Only WaDropdown has a menu that can be pressed, and has room for content in a menu and room for content. |
| [MenuItems](../rhodist-pilot-headlessui/headlessui-vue-menuitems.md) | @headlessui/vue | Vue | 84.4 | Both are menus. Both have a menu that can carry a label, take focus and show content. | Only this one has a menu that can run in a set direction. Only MenuItems has a menu that can track an active item and respond to keys. |
| [Menu · @fixture/feature-barrel-compound](../rhodist-pilot-known-components/fixture-feature-barrel-compound-menu.md) | @fixture/feature-barrel-compound | React | 80.9 | Both are menus. Both have a menu that can carry a label and show content. | Only this one has a menu that can run in a set direction and take focus. Only Menu · @fixture/feature-barrel-compound can appear only sometimes, and has room for content in a menu. |
| [Menu · @rc-component/menu](../react-component-menu/rc-component-menu-menu.md) | @rc-component/menu | React | 73.2 | Both are menus. Both can show content, and have a menu that can take focus. | Only this one has a menu that can run in a set direction, carry a label and show content. Only Menu · @rc-component/menu can be hidden, and has a menu that can respond to keys. |
| [SubMenuList](../react-component-menu/rc-component-menu-submenulist.md) | @rc-component/menu | React | 76.8 | Both are menus. Both have a menu that can show content. | Only this one has a menu that can run in a set direction, carry a label and take focus. Only SubMenuList has room for content in a menu. |
| [DropdownMenu](../rhodist-pilot-spark-android/spark-dropdownmenu.md) | spark | Jetpack Compose | 67.4 | Both are menus. Both have a menu. | Only this one has a menu that can run in a set direction, carry a label and take focus. Only DropdownMenu has a menu that can open and close. |
| [MenuFilterList](base-ui-react-menufilterlist.md) | @base-ui/react | React | 80.1 | Both are menus. Both can take focus, and have a menu that can show content. | Only this one has a menu that can run in a set direction and carry a label. Only MenuFilterList can react to focus, react to hover and be pressed. |
| [ContextMenuSubContent](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenusubcontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menus. Both can take focus, and have a menu that can show content. | Only this one has a menu that can run in a set direction and carry a label. Only ContextMenuSubContent can react to focus, respond to keys and be pressed. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
