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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, disabled, id. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 22. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 506 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 39870 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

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
