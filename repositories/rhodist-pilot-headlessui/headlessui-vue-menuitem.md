---
name: MenuItem
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/menu/menu.ts
framework: Vue
written or installed: written
owner: none
score: 83.64
findings:
  - component description
  - edge case coverage
  - input documentation
  - simple functions
  - small files
  - state coverage
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# MenuItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MenuItem"]{1.0000, 1.0000, 1.0000, 0.0714, 0.8000, 1.0000, 0.7928, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, disabled, id. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 22 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 506 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 39.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["MenuItem"] --> u0["Dialog"]
  c --> u1["MenuWithFloatingUi"]
  c --> u2["MenuWithPopper"]
  c --> u3["MenuWithTransition"]
  c --> u4["MenuWithTransitionAndPopper"]
  c --> u5["MultipleElements"]
```

**Components built on MenuItem**

- [Dialog](playground-vue-dialog.md)
- [MenuWithFloatingUi](playground-vue-menuwithfloatingui.md)
- [MenuWithPopper](playground-vue-menuwithpopper.md)
- [MenuWithTransition](playground-vue-menuwithtransition.md)
- [MenuWithTransitionAndPopper](playground-vue-menuwithtransitionandpopper.md)
- [MultipleElements](playground-vue-playgrounds-vue-src-components-menu-multiple-elements-multipleelements.md)

## Similarity

```mermaid
quadrantChart
    title MenuItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuItem · headlessui/vue: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuItem · bits-ui: [0.72, 0.32]
    MenuItem · fixture/feature-barrel-compound: [0.62, 0.38]
    NzAutocompleteOption: [0.50, 0.38]
    ContextMenuItem: [0.49, 0.28]
    ContextMenuSubTrigger: [0.49, 0.28]
    DropdownMenuItem: [0.49, 0.30]
    DropdownMenuSubTrigger: [0.49, 0.30]
    MenubarItem: [0.49, 0.27]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-menuitem.md) | bits-ui | Svelte | 72.6 | Both are menu items. Both have a menu item that can take focus, be pressed, react to focus and react to hover. | Only MenuItem · bits-ui can appear only sometimes, has a menu item that can respond to keys, and has room for content in a menu item. |
| [MenuItem · @fixture/feature-barrel-compound](../rhodist-pilot-known-components/fixture-feature-barrel-compound-menuitem.md) | @fixture/feature-barrel-compound | React | 76.2 | Both are menu items. Both have a menu item that can take focus, be pressed, show content and be disabled. | Only this one has a menu item that can react to focus and react to hover. Only MenuItem · @fixture/feature-barrel-compound has room for content in a menu item. |
| [NzAutocompleteOption](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzautocompleteoption.md) | ng-zorro-antd | Angular | 76.3 | Both are menu items. Both have a menu item that can be pressed, react to hover and be disabled. | Only this one has a menu item that can take focus, react to focus and show content. Only NzAutocompleteOption has a menu item that can be selected, and has room for content in a menu item. |
| [ContextMenuItem](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu items. Both have a menu item that can react to focus, react to hover, show content and be disabled. | Only this one has a menu item that can take focus and be pressed. Only ContextMenuItem has text that can react to focus, respond to keys and take focus. |
| [ContextMenuSubTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenusubtrigger.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu items. Both have a menu item that can react to focus, react to hover, show content and be disabled. | Only this one has a menu item that can take focus and be pressed. Only ContextMenuSubTrigger has text that can react to focus, respond to keys and take focus. |
| [DropdownMenuItem](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu items. Both have a menu item that can react to focus, react to hover, show content and be disabled. | Only this one has a menu item that can take focus and be pressed. Only DropdownMenuItem has text that can react to focus, respond to keys and take focus. |
| [DropdownMenuSubTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenusubtrigger.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu items. Both have a menu item that can react to focus, react to hover, show content and be disabled. | Only this one has a menu item that can take focus and be pressed. Only DropdownMenuSubTrigger has text that can react to focus, respond to keys and take focus. |
| [MenubarItem](../rhodist-pilot-primitives/radix-ui-react-menubar-menubaritem.md) | @radix-ui/react-menubar | React | 69.8 | Both are menu items. Both have a menu item that can react to focus, react to hover, show content and be disabled. | Only this one has a menu item that can take focus and be pressed. Only MenubarItem has text that can react to focus, respond to keys and take focus. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
