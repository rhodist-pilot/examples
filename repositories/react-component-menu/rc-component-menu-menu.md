---
name: Menu
repository: react-component/menu
source: es/Menu.js
framework: React
written or installed: installed
author: yiminghe@gmail.com, hualei5280@gmail.com
score: 73.24
findings:
  - component description
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - focus management
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.6.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Menu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Menu
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Menu"]{0.8824, 1.0000, 0.7005, 0.0608, 0.5238, 0.7347, 1.0000, 0.8000, 0.1809, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, rootClassName, classNames, styles, items, children, disabled, disabledOverflow, mode, inlineCollapsed, defaultOpenKeys, openKeys, activeKey, defaultActiveFirst, selectable, multiple, defaultSelectedKeys, selectedKeys, onSelect, onDeselect, inlineIndent, subMenuOpenDelay, subMenuCloseDelay, forceSubMenuRender, triggerSubMenuAction, builtinPlacements, itemIcon, expandIcon, overflowedIndicator, overflowedIndicatorPopupClassName, getPopupContainer, onClick, onOpenChange, \_internalComponents, popupRender, style, className, tabIndex, id, onKeyDown, openAnimation, openTransitionName. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 30 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 185.8 KB of code from outside its repository, mostly from @rc-component/trigger, @rc-component/util, @rc-component/motion. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 54.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 47 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: overflowedIndicator (slot), \_internalRenderMenuItem (slot), \_internalRenderSubMenuItem (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Complexity.** One function has 46 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 355 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 5 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Menu.js:1`: '\_extends' is a function.
  - `Menu.js:99`: React Hook useMemo has a missing dependency: 'prefixCls'
  - `Menu.js:151`: React Hook useEffect has missing dependencies: 'setMergedOpenKeys', 'triggerOpenKeys', 'inlineCacheOpenKeys', and 'isInlineMode'
  - `Menu.js:164`: React Hook useEffect has a missing dependency: 'isInlineMode'
  - `Menu.js:193`: React Hook useEffect has missing dependencies: 'refreshOverflowKeys', and 'childList'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["IdContext.Provider"] --> c["Menu"]
  p1["MenuContextProvider"] --> c
  p2["Overflow"] --> c
  p3["PathRegisterContext.Provider"] --> c
  p4["PathUserContext.Provider"] --> c
  p5["PrivateContext.Provider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Menu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Menu: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuItems: [0.52, 0.69]
    MenuList: [0.40, 0.75]
    WaDropdown: [0.34, 0.50]
    DropdownMenu: [0.29, 0.40]
    ContextMenuSubContent: [0.27, 0.46]
    DropdownMenuSubContent: [0.27, 0.48]
    MenubarSubContent: [0.27, 0.44]
    MenuSubContent: [0.27, 0.33]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuItems](../rhodist-pilot-headlessui/headlessui-vue-menuitems.md) | @headlessui/vue | Vue | 84.4 | Both are menus. Both can show content, and have a menu that can respond to keys and take focus. | Only this one can be hidden. Only MenuItems has a menu that can track an active item, carry a label and show content. |
| [MenuList](../mui-base-ui/base-ui-react-menulist.md) | @base-ui/react | React | 88.3 | Both are menus. Both can show content, and have a menu that can take focus. | Only this one can be hidden, and has a menu that can respond to keys. Only MenuList has a menu that can run in a set direction, carry a label and show content. |
| [WaDropdown](../rhodist-pilot-webawesome/awesome-me-webawesome-wadropdown.md) | @awesome.me/webawesome | Lit | 73.3 | Both are menus. Both can show content, and have a menu that can take focus. | Only this one can be hidden, and has a menu that can respond to keys. Only WaDropdown has a menu that can be pressed, run in a set direction and show content. |
| [DropdownMenu](../rhodist-pilot-spark-android/spark-dropdownmenu.md) | spark | Jetpack Compose | 67.4 | Both are menus. Both have a menu. | Only this one can be hidden, and has a menu that can respond to keys and take focus. Only DropdownMenu has a menu that can open and close. |
| [ContextMenuSubContent](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenusubcontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menus. Both can respond to keys, take focus and show content. | Only this one can be hidden. Only ContextMenuSubContent can react to focus and be pressed, and has a menu that can show content. |
| [DropdownMenuSubContent](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenusubcontent.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menus. Both can respond to keys, take focus and show content. | Only this one can be hidden. Only DropdownMenuSubContent can react to focus and be pressed, and has a menu that can show content. |
| [MenubarSubContent](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarsubcontent.md) | @radix-ui/react-menubar | React | 69.8 | Both are menus. Both can respond to keys, take focus and show content. | Only this one can be hidden. Only MenubarSubContent can react to focus and be pressed, and has a menu that can show content. |
| [MenuSubContent](../rhodist-pilot-primitives/radix-ui-react-menu-menusubcontent.md) | @radix-ui/react-menu | React | 63.1 | Both are menus. Both can respond to keys, take focus and show content. | Only this one can be hidden. Only MenuSubContent can react to focus and be pressed, and has a menu that can show content. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
