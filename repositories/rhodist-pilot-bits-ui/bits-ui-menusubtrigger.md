---
name: MenuSubTrigger
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/menu/components/menu-sub-trigger.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 72.17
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
very similar components:
  - MenubarTrigger
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MenuSubTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuSubTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["MenuSubTrigger"]{1.0000, 1.0000, 0.7381, 0.2143, 0.0000, 0.7857, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, ref, children, child. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.3 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["FloatingLayerAnchor"] --> c["MenuSubTrigger"]
```

## Similarity

```mermaid
quadrantChart
    title MenuSubTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuSubTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    MenubarTrigger · bits-ui: [0.75, 0.48]
    Menu.SubMenu: [0.54, 0.54]
    SubMenu: [0.54, 0.52]
    MenuItem · bits-ui: [0.53, 0.51]
    MenubarTrigger · radix-ui/react-menubar: [0.49, 0.60]
    MenuItem · headlessui/vue: [0.39, 0.69]
    MenuWithTransition: [0.34, 0.31]
    MenuWithTransitionAndPopper: [0.34, 0.31]
```

The most similar is MenubarTrigger · bits-ui. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenubarTrigger · bits-ui](bits-ui-menubartrigger.md) | bits-ui | Svelte | 70.7 | Both have a menu item that can respond to keys, control another part, open and close and open a popup. | Not found in either: what it is for. |
| [Menu.SubMenu](../rhodist-pilot-ant-design/antd-menu-submenu.md) | antd | React | 74.8 | Both have a menu item that can control another part, open and close, open a popup and take focus. | Only this one has a menu item that can respond to keys. Only Menu.SubMenu has a menu item that can carry a label, and has text in a menu item. Not found in either: what it is for. |
| [SubMenu](../react-component-menu/rc-component-menu-submenu.md) | @rc-component/menu | React | 73.6 | Both have a menu item that can control another part, open and close, open a popup and take focus. | Only this one has a menu item that can respond to keys. Only SubMenu has a menu item that can carry a label, and has text in a menu item. Not found in either: what it is for. |
| [MenuItem · bits-ui](bits-ui-menuitem.md) | bits-ui | Svelte | 72.6 | Both have a menu item that can respond to keys, take focus, be pressed and react to focus. | Only this one has a menu item that can control another part, open and close and open a popup. Not found in this one: what it is for. |
| [MenubarTrigger · @radix-ui/react-menubar](../rhodist-pilot-primitives/radix-ui-react-menubar-menubartrigger.md) | @radix-ui/react-menubar | React | 78.1 | Both have a menu item that can respond to keys, control another part, open and close and open a popup. | Only this one has a menu item that can take focus, and has room for content in a menu item. Only MenubarTrigger · @radix-ui/react-menubar has text that can react to focus, respond to keys and take focus. Not found in this one: what it is for. |
| [MenuItem · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-menuitem.md) | @headlessui/vue | Vue | 83.6 | Both have a menu item that can take focus, be pressed, react to focus and react to hover. | Only this one has a menu item that can respond to keys, control another part and open and close. Not found in this one: what it is for. |
| [MenuWithTransition](../rhodist-pilot-headlessui/playground-vue-menuwithtransition.md) | playground-vue | Vue | 60.6 | Both have a menu item that can take focus, be pressed, react to focus and react to hover. | Only this one can appear only sometimes, and has room for content in a menu item and room for content. Only MenuWithTransition has a menu that can track an active item, respond to keys and carry a label. Not found in either: what it is for. |
| [MenuWithTransitionAndPopper](../rhodist-pilot-headlessui/playground-vue-menuwithtransitionandpopper.md) | playground-vue | Vue | 60.6 | Both have a menu item that can take focus, be pressed, react to focus and react to hover. | Only this one can appear only sometimes, and has room for content in a menu item and room for content. Only MenuWithTransitionAndPopper has a menu that can track an active item, respond to keys and carry a label. Not found in either: what it is for. |
