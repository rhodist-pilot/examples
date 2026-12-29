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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: id, ref, children, child. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.3 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
    MenubarTrigger · radix-ui/react-menubar: [0.49, 0.62]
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
| [MenubarTrigger · @radix-ui/react-menubar](../rhodist-pilot-primitives/radix-ui-react-menubar-menubartrigger.md) | @radix-ui/react-menubar | React | 79.5 | Both have a menu item that can respond to keys, control another part, open and close and open a popup. | Only this one has a menu item that can take focus, and has room for content in a menu item. Only MenubarTrigger · @radix-ui/react-menubar has text that can react to focus, respond to keys and take focus. Not found in this one: what it is for. |
| [MenuItem · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-menuitem.md) | @headlessui/vue | Vue | 83.6 | Both have a menu item that can take focus, be pressed, react to focus and react to hover. | Only this one has a menu item that can respond to keys, control another part and open and close. Not found in this one: what it is for. |
| [MenuWithTransition](../rhodist-pilot-headlessui/playground-vue-menuwithtransition.md) | playground-vue | Vue | 60.6 | Both have a menu item that can take focus, be pressed, react to focus and react to hover. | Only this one can appear only sometimes, and has room for content in a menu item and room for content. Only MenuWithTransition has a menu that can track an active item, respond to keys and carry a label. Not found in either: what it is for. |
| [MenuWithTransitionAndPopper](../rhodist-pilot-headlessui/playground-vue-menuwithtransitionandpopper.md) | playground-vue | Vue | 60.6 | Both have a menu item that can take focus, be pressed, react to focus and react to hover. | Only this one can appear only sometimes, and has room for content in a menu item and room for content. Only MenuWithTransitionAndPopper has a menu that can track an active item, respond to keys and carry a label. Not found in either: what it is for. |
