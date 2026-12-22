---
name: Menu
repository: rhodist-pilot/known-components
source: feature-barrel-compound/src/Menu/Menu.tsx
framework: React
written or installed: written
owner: none
score: 80.94
findings:
  - component description
  - edge case coverage
  - element access
  - style overrides
  - test existence
  - usage examples
very similar components: none
component version: 1.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Menu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Menu
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Menu"]{1.0000, 1.0000, 0.8333, 0.6875, 0.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Menu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Menu: [0.93, 0.50] radius: 8, color: #1a7f37
    SubMenuList: [0.51, 0.43]
    MenuList: [0.48, 0.62]
    MenuItems: [0.43, 0.56]
    WaDropdown: [0.36, 0.37]
    ContextMenuSubContent: [0.27, 0.33]
    DropdownMenuSubContent: [0.27, 0.35]
    MenubarSubContent: [0.27, 0.31]
    MenuSubContent: [0.27, 0.20]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SubMenuList](../react-component-menu/rc-component-menu-submenulist.md) | @rc-component/menu | React | 76.8 | Both are menus. Both have a menu that can show content, and have room for content in a menu. | Only this one can appear only sometimes, and has a menu that can carry a label. |
| [MenuList](../mui-base-ui/base-ui-react-menulist.md) | @base-ui/react | React | 88.3 | Both are menus. Both have a menu that can carry a label and show content. | Only this one can appear only sometimes, and has room for content in a menu. Only MenuList has a menu that can run in a set direction and take focus. |
| [MenuItems](../rhodist-pilot-headlessui/headlessui-vue-menuitems.md) | @headlessui/vue | Vue | 84.4 | Both are menus. Both have a menu that can carry a label and show content. | Only this one can appear only sometimes, and has room for content in a menu. Only MenuItems has a menu that can track an active item, respond to keys and take focus. |
| [WaDropdown](../rhodist-pilot-webawesome/awesome-me-webawesome-wadropdown.md) | @awesome.me/webawesome | Lit | 73.3 | Both are menus. Both have a menu that can show content, and have room for content in a menu. | Only this one can appear only sometimes, and has a menu that can carry a label. Only WaDropdown has a menu that can be pressed, run in a set direction and take focus. |
| [ContextMenuSubContent](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenusubcontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menus. Both can appear only sometimes, and have a menu that can show content. | Only this one has a menu that can carry a label, and has room for content in a menu. Only ContextMenuSubContent can react to focus, respond to keys and take focus. |
| [DropdownMenuSubContent](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenusubcontent.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menus. Both can appear only sometimes, and have a menu that can show content. | Only this one has a menu that can carry a label, and has room for content in a menu. Only DropdownMenuSubContent can react to focus, respond to keys and take focus. |
| [MenubarSubContent](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarsubcontent.md) | @radix-ui/react-menubar | React | 69.8 | Both are menus. Both can appear only sometimes, and have a menu that can show content. | Only this one has a menu that can carry a label, and has room for content in a menu. Only MenubarSubContent can react to focus, respond to keys and take focus. |
| [MenuSubContent](../rhodist-pilot-primitives/radix-ui-react-menu-menusubcontent.md) | @radix-ui/react-menu | React | 63.1 | Both are menus. Both can appear only sometimes, and have a menu that can show content. | Only this one has a menu that can carry a label, and has room for content in a menu. Only MenuSubContent can react to focus, respond to keys and take focus. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
