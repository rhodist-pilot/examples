---
name: DropdownMenu
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/menu/DropdownMenu.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 67.43
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - focus management
  - input documentation
  - input naming
  - locale aware formatting
  - small files
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# DropdownMenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownMenu
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["DropdownMenu"]{0.0000, 1.0000, 0.7857, 0.5447, 0.8923, 0.3334, 0.9225, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling.

### Findings

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, properties, scrollState, content. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 2 found. _Effort: small._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **File size.** The component is 579 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title DropdownMenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    ComponentQuickActionsMenu: [0.40, 0.44]
    ConfiguratorComponentMenu: [0.40, 0.44]
    Menu · rc-component/menu: [0.29, 0.60]
    MenuItems: [0.29, 0.78]
    MenuList: [0.29, 0.85]
    NSubmenu: [0.29, 0.53]
    Menu · fixture/feature-barrel-compound: [0.24, 0.73]
    SubMenuList: [0.24, 0.66]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComponentQuickActionsMenu](spark-catalog-componentquickactionsmenu.md) | spark-catalog | Jetpack Compose | 64.0 | Both are menus. Both have a menu that can open and close. | Only ComponentQuickActionsMenu has a menu item that can be pressed, and has an image that can show an image or media and carry a label. |
| [ConfiguratorComponentMenu](spark-catalog-configuratorcomponentmenu.md) | spark-catalog | Jetpack Compose | 64.1 | Both are menus. Both have a menu that can open and close. | Only ConfiguratorComponentMenu has a menu item that can be pressed, and has an image that can show an image or media and carry a label. |
| [Menu · @rc-component/menu](../react-component-menu/rc-component-menu-menu.md) | @rc-component/menu | React | 73.2 | Both are menus. Both have a menu. | Only this one has a menu that can open and close. Only Menu · @rc-component/menu can be hidden, and has a menu that can respond to keys and take focus. |
| [MenuItems](../rhodist-pilot-headlessui/headlessui-vue-menuitems.md) | @headlessui/vue | Vue | 84.4 | Both are menus. Both have a menu. | Only this one has a menu that can open and close. Only MenuItems has a menu that can track an active item, respond to keys and carry a label. |
| [MenuList](../mui-base-ui/base-ui-react-menulist.md) | @base-ui/react | React | 88.3 | Both are menus. Both have a menu. | Only this one has a menu that can open and close. Only MenuList has a menu that can run in a set direction, carry a label and take focus. |
| [NSubmenu](../rhodist-pilot-naive-ui/naive-ui-nsubmenu.md) | naive-ui | Vue | 69.0 | Both are menus. Both have a menu that can open and close. | Only NSubmenu can work in a form, has a menu that can show content, and has text that can be disabled. |
| [Menu · @fixture/feature-barrel-compound](../rhodist-pilot-known-components/fixture-feature-barrel-compound-menu.md) | @fixture/feature-barrel-compound | React | 80.9 | Both are menus. Both have a menu. | Only this one has a menu that can open and close. Only Menu · @fixture/feature-barrel-compound has a menu that can carry a label and show content, and has room for content in a menu. |
| [SubMenuList](../react-component-menu/rc-component-menu-submenulist.md) | @rc-component/menu | React | 76.8 | Both are menus. Both have a menu. | Only this one has a menu that can open and close. Only SubMenuList has a menu that can show content, and has room for content in a menu. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
