---
name: SubMenuList
repository: react-component/menu
source: es/SubMenu/SubMenuList.js
framework: React
written or installed: installed
author: yiminghe@gmail.com, hualei5280@gmail.com
score: 76.77
findings:
  - component description
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - tree shakability
very similar components: none
component version: 1.6.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SubMenuList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SubMenuList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SubMenuList"]{1.0000, 1.0000, 0.8333, 0.0000, 0.5238, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 27.7 KB of code from outside its repository, mostly from @rc-component/util, is-mobile, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `SubMenuList.js:1`: '\_extends' is a function.

## Similarity

```mermaid
quadrantChart
    title SubMenuList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SubMenuList: [0.93, 0.50] radius: 8, color: #1a7f37
    Menu: [0.51, 0.57]
    WaDropdown: [0.37, 0.44]
    MenuList: [0.34, 0.69]
    MenuItems: [0.32, 0.63]
    MenuFilterList: [0.28, 0.55]
    ContextMenuSubContent: [0.28, 0.40]
    DropdownMenuSubContent: [0.28, 0.42]
    MenubarSubContent: [0.28, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Menu](../rhodist-pilot-known-components/fixture-feature-barrel-compound-menu.md) | @fixture/feature-barrel-compound | React | 80.9 | Both are menus. Both have a menu that can show content, and have room for content in a menu. | Only Menu can appear only sometimes, and has a menu that can carry a label. |
| [WaDropdown](../rhodist-pilot-webawesome/awesome-me-webawesome-wadropdown.md) | @awesome.me/webawesome | Lit | 73.3 | Both are menus. Both have a menu that can show content, and have room for content in a menu. | Only WaDropdown has a menu that can be pressed, run in a set direction and take focus. |
| [MenuList](../mui-base-ui/base-ui-react-menulist.md) | @base-ui/react | React | 88.3 | Both are menus. Both have a menu that can show content. | Only this one has room for content in a menu. Only MenuList has a menu that can run in a set direction, carry a label and take focus. |
| [MenuItems](../rhodist-pilot-headlessui/headlessui-vue-menuitems.md) | @headlessui/vue | Vue | 84.4 | Both are menus. Both have a menu that can show content. | Only this one has room for content in a menu. Only MenuItems has a menu that can track an active item, respond to keys and carry a label. |
| [MenuFilterList](../mui-base-ui/base-ui-react-menufilterlist.md) | @base-ui/react | React | 80.1 | Both are menus. Both have a menu that can show content. | Only this one has room for content in a menu. Only MenuFilterList can react to focus, react to hover and take focus. |
| [ContextMenuSubContent](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenusubcontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menus. Both have a menu that can show content. | Only this one has room for content in a menu. Only ContextMenuSubContent can react to focus, respond to keys and take focus. |
| [DropdownMenuSubContent](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenusubcontent.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menus. Both have a menu that can show content. | Only this one has room for content in a menu. Only DropdownMenuSubContent can react to focus, respond to keys and take focus. |
| [MenubarSubContent](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarsubcontent.md) | @radix-ui/react-menubar | React | 69.8 | Both are menus. Both have a menu that can show content. | Only this one has room for content in a menu. Only MenubarSubContent can react to focus, respond to keys and take focus. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
