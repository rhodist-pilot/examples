---
name: MenuItem
repository: rhodist-pilot/known-components
source: feature-barrel-compound/src/Menu/MenuItem.tsx
framework: React
written or installed: written
owner: none
score: 76.24
findings:
  - component description
  - edge case coverage
  - element access
  - labels from page
  - null tolerance
  - style overrides
  - test existence
  - usage examples
very similar components: none
component version: 1.0.0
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
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["MenuItem"]{0.8333, 1.0000, 0.8333, 0.7500, 0.0000, 1.0000, 1.0000, 1.0000, 1.0000, 0.5000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has only 2 usage examples. Add examples of common uses. _Effort: small._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title MenuItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuItem · fixture/feature-barrel-compound: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuItem · headlessui/vue: [0.62, 0.62]
    MenuItem · bits-ui: [0.58, 0.44]
    NzAutocompleteOption: [0.49, 0.50]
    WaDropdownItem: [0.33, 0.46]
    ContextMenuItem: [0.33, 0.41]
    ContextMenuSubTrigger: [0.33, 0.41]
    DropdownMenuItem: [0.33, 0.43]
    DropdownMenuSubTrigger: [0.33, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuItem · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-menuitem.md) | @headlessui/vue | Vue | 83.6 | Both are menu items. Both have a menu item that can take focus, be pressed, show content and be disabled. | Only this one has room for content in a menu item. Only MenuItem · @headlessui/vue has a menu item that can react to focus and react to hover. |
| [MenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-menuitem.md) | bits-ui | Svelte | 72.6 | Both are menu items. Both have a menu item that can take focus, be pressed, show content and be disabled. | Only MenuItem · bits-ui has a menu item that can respond to keys, react to focus and react to hover. |
| [NzAutocompleteOption](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzautocompleteoption.md) | ng-zorro-antd | Angular | 76.3 | Both are menu items. Both have a menu item that can be pressed and be disabled, and have room for content in a menu item. | Only this one has a menu item that can take focus and show content. Only NzAutocompleteOption has a menu item that can be selected and react to hover. |
| [WaDropdownItem](../rhodist-pilot-webawesome/awesome-me-webawesome-wadropdownitem.md) | @awesome.me/webawesome | Lit | 74.1 | Both are menu items. Both have a menu item that can take focus, be pressed, show content and be disabled. | Only WaDropdownItem has a menu that can be hidden, has a menu item that can be on or off, and has a link that can download a file. |
| [ContextMenuItem](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu items. Both can take focus and be pressed, and have a menu item that can show content and be disabled. | Only this one has a menu item that can take focus and be pressed, and has room for content in a menu item. Only ContextMenuItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [ContextMenuSubTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenusubtrigger.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu items. Both can take focus and be pressed, and have a menu item that can show content and be disabled. | Only this one has a menu item that can take focus and be pressed, and has room for content in a menu item. Only ContextMenuSubTrigger has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [DropdownMenuItem](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu items. Both can take focus and be pressed, and have a menu item that can show content and be disabled. | Only this one has a menu item that can take focus and be pressed, and has room for content in a menu item. Only DropdownMenuItem has a menu item that can react to focus and react to hover, and has text that can react to focus. |
| [DropdownMenuSubTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenusubtrigger.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu items. Both can take focus and be pressed, and have a menu item that can show content and be disabled. | Only this one has a menu item that can take focus and be pressed, and has room for content in a menu item. Only DropdownMenuSubTrigger has a menu item that can react to focus and react to hover, and has text that can react to focus. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
