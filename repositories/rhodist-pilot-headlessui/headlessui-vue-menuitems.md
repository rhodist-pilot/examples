---
name: MenuItems
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/menu/menu.ts
framework: Vue
written or installed: written
owner: none
score: 84.37
findings:
  - component description
  - edge case coverage
  - input documentation
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-104857db1256
---

# MenuItems

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuItems
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MenuItems"]{1.0000, 1.0000, 1.0000, 0.0714, 0.7400, 1.0000, 0.7928, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, static, unmount, id. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 22 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 506 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 39.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 6.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["MenuItems"] --> u0["Dialog"]
  c --> u1["Menu"]
  c --> u2["MenuWithFloatingUi"]
  c --> u3["MenuWithPopper"]
  c --> u4["MenuWithTransition"]
  c --> u5["MenuWithTransitionAndPopper"]
  c --> u6["MultipleElements"]
```

**Components built on MenuItems**

- [Dialog](playground-vue-dialog.md)
- [Menu](playground-vue-menu.md)
- [MenuWithFloatingUi](playground-vue-menuwithfloatingui.md)
- [MenuWithPopper](playground-vue-menuwithpopper.md)
- [MenuWithTransition](playground-vue-menuwithtransition.md)
- [MenuWithTransitionAndPopper](playground-vue-menuwithtransitionandpopper.md)
- [MultipleElements](playground-vue-playgrounds-vue-src-components-menu-multiple-elements-multipleelements.md)

## Similarity

```mermaid
quadrantChart
    title MenuItems
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuItems: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuList: [0.53, 0.57]
    Menu · rc-component/menu: [0.52, 0.31]
    Menu · fixture/feature-barrel-compound: [0.43, 0.44]
    Menu · playground-vue: [0.43, 0.03]
    WaDropdown: [0.36, 0.31]
    SubMenuList: [0.32, 0.37]
    ContextMenuSubContent: [0.30, 0.27]
    DropdownMenuSubContent: [0.30, 0.29]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuList](../mui-base-ui/base-ui-react-menulist.md) | @base-ui/react | React | 88.3 | Both are menus. Both have a menu that can carry a label, take focus and show content. | Only this one has a menu that can track an active item and respond to keys. Only MenuList has a menu that can run in a set direction. |
| [Menu · @rc-component/menu](../react-component-menu/rc-component-menu-menu.md) | @rc-component/menu | React | 73.2 | Both are menus. Both can show content, and have a menu that can respond to keys and take focus. | Only this one has a menu that can track an active item, carry a label and show content. Only Menu · @rc-component/menu can be hidden. |
| [Menu · @fixture/feature-barrel-compound](../rhodist-pilot-known-components/fixture-feature-barrel-compound-menu.md) | @fixture/feature-barrel-compound | React | 80.9 | Both are menus. Both have a menu that can carry a label and show content. | Only this one has a menu that can track an active item, respond to keys and take focus. Only Menu · @fixture/feature-barrel-compound can appear only sometimes, and has room for content in a menu. |
| [Menu · playground-vue](playground-vue-menu.md) | playground-vue | Vue | 54.8 | Both have a menu that can track an active item, respond to keys, carry a label and take focus. | Only Menu · playground-vue can open a popup, open and close and control another part. Not found in Menu · playground-vue: what it is for. |
| [WaDropdown](../rhodist-pilot-webawesome/awesome-me-webawesome-wadropdown.md) | @awesome.me/webawesome | Lit | 73.3 | Both are menus. Both have a menu that can take focus and show content. | Only this one has a menu that can track an active item, respond to keys and carry a label. Only WaDropdown has a menu that can be pressed and run in a set direction, and has room for content in a menu. |
| [SubMenuList](../react-component-menu/rc-component-menu-submenulist.md) | @rc-component/menu | React | 76.8 | Both are menus. Both have a menu that can show content. | Only this one has a menu that can track an active item, respond to keys and carry a label. Only SubMenuList has room for content in a menu. |
| [ContextMenuSubContent](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenusubcontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menus. Both can respond to keys and take focus, and have a menu that can show content. | Only this one has a menu that can track an active item and carry a label. Only ContextMenuSubContent can react to focus, be pressed and appear only sometimes. |
| [DropdownMenuSubContent](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenusubcontent.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menus. Both can respond to keys and take focus, and have a menu that can show content. | Only this one has a menu that can track an active item and carry a label. Only DropdownMenuSubContent can react to focus, be pressed and appear only sometimes. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
