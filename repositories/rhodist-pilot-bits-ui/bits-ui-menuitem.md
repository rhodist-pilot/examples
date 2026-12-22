---
name: MenuItem
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/menu/components/menu-item.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 72.56
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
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
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["MenuItem"]{1.0000, 1.0000, 0.7755, 0.2143, 0.0000, 0.7857, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: child, children, ref, id. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.2 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title MenuItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuItem · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuItem · headlessui/vue: [0.72, 0.68]
    MenuItem · fixture/feature-barrel-compound: [0.58, 0.56]
    MenubarTrigger: [0.53, 0.47]
    MenuSubTrigger: [0.53, 0.49]
    NzAutocompleteOption: [0.49, 0.56]
    ContextMenuItem: [0.49, 0.47]
    ContextMenuSubTrigger: [0.49, 0.47]
    DropdownMenuItem: [0.49, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuItem · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-menuitem.md) | @headlessui/vue | Vue | 83.6 | Both are menu items. Both have a menu item that can take focus, be pressed, react to focus and react to hover. | Only this one can appear only sometimes, has a menu item that can respond to keys, and has room for content in a menu item. |
| [MenuItem · @fixture/feature-barrel-compound](../rhodist-pilot-known-components/fixture-feature-barrel-compound-menuitem.md) | @fixture/feature-barrel-compound | React | 76.2 | Both are menu items. Both have a menu item that can take focus, be pressed, show content and be disabled. | Only this one has a menu item that can respond to keys, react to focus and react to hover. |
| [MenubarTrigger](bits-ui-menubartrigger.md) | bits-ui | Svelte | 70.7 | Both have a menu item that can respond to keys, take focus, be pressed and react to focus. | Only MenubarTrigger has a menu item that can control another part, open and close and open a popup. Not found in MenubarTrigger: what it is for. |
| [MenuSubTrigger](bits-ui-menusubtrigger.md) | bits-ui | Svelte | 72.2 | Both have a menu item that can respond to keys, take focus, be pressed and react to focus. | Only MenuSubTrigger has a menu item that can control another part, open and close and open a popup. Not found in MenuSubTrigger: what it is for. |
| [NzAutocompleteOption](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzautocompleteoption.md) | ng-zorro-antd | Angular | 76.3 | Both are menu items. Both have a menu item that can be pressed, react to hover and be disabled, and have room for content in a menu item. | Only this one has a menu item that can respond to keys, take focus and react to focus. Only NzAutocompleteOption has a menu item that can be selected. |
| [ContextMenuItem](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu items. Both have a menu item that can react to focus, react to hover, show content and be disabled. | Only this one has a menu item that can respond to keys, take focus and be pressed. Only ContextMenuItem has text that can react to focus, respond to keys and take focus. |
| [ContextMenuSubTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenusubtrigger.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu items. Both have a menu item that can react to focus, react to hover, show content and be disabled. | Only this one has a menu item that can respond to keys, take focus and be pressed. Only ContextMenuSubTrigger has text that can react to focus, respond to keys and take focus. |
| [DropdownMenuItem](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu items. Both have a menu item that can react to focus, react to hover, show content and be disabled. | Only this one has a menu item that can respond to keys, take focus and be pressed. Only DropdownMenuItem has text that can react to focus, respond to keys and take focus. |
