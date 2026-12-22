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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, static, unmount, id. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 22. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 506 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 39870 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 6314 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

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
