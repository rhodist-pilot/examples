---
name: Menu.SubMenu
repository: rhodist-pilot/ant-design
source: components/menu/SubMenu.tsx
framework: React
written or installed: written
owner: none
score: 74.84
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - style overrides
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Menu.SubMenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Menu.SubMenu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Menu.SubMenu"]{1.0000, 0.5556, 0.2143, 0.9200, 0.5000, 1.0000, 1.0000, 0.2000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: title, children, icon, theme, popupClassName. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 351.6 KB of code from outside its repository, mostly from @rc-component/trigger, @rc-component/menu, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 34.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 5.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: title (slot), icon (slot). Rename them to match. _Effort: large._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["MenuContext.Provider"] --> c["Menu.SubMenu"]
  p1["RcSubMenu"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Menu.SubMenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Menu.SubMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    SubMenu: [0.71, 0.48]
    MenubarTrigger · bits-ui: [0.54, 0.43]
    MenuSubTrigger: [0.54, 0.46]
    MenubarTrigger · radix-ui/react-menubar: [0.42, 0.58]
    MenuItem · headlessui/vue: [0.33, 0.65]
    MenuItem · bits-ui: [0.33, 0.46]
    MenuWithTransition: [0.31, 0.26]
    MenuWithTransitionAndPopper: [0.31, 0.26]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SubMenu](../react-component-menu/rc-component-menu-submenu.md) | @rc-component/menu | React | 73.6 | Both have a menu item that can carry a label, control another part, open and close and open a popup. | Not found in either: what it is for. |
| [MenubarTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-menubartrigger.md) | bits-ui | Svelte | 70.7 | Both have a menu item that can control another part, open and close, open a popup and take focus. | Only this one has a menu item that can carry a label, and has text in a menu item. Only MenubarTrigger · bits-ui has a menu item that can respond to keys. Not found in either: what it is for. |
| [MenuSubTrigger](../rhodist-pilot-bits-ui/bits-ui-menusubtrigger.md) | bits-ui | Svelte | 72.2 | Both have a menu item that can control another part, open and close, open a popup and take focus. | Only this one has a menu item that can carry a label, and has text in a menu item. Only MenuSubTrigger has a menu item that can respond to keys. Not found in either: what it is for. |
| [MenubarTrigger · @radix-ui/react-menubar](../rhodist-pilot-primitives/radix-ui-react-menubar-menubartrigger.md) | @radix-ui/react-menubar | React | 79.5 | Both have a menu item that can control another part, open and close, open a popup and be pressed. | Only this one has a menu item that can carry a label and take focus, and has text in a menu item. Only MenubarTrigger · @radix-ui/react-menubar has a menu item that can respond to keys, and has text that can react to focus and respond to keys. Not found in this one: what it is for. |
| [MenuItem · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-menuitem.md) | @headlessui/vue | Vue | 83.6 | Both have a menu item that can take focus, be pressed, react to focus and show content. | Only this one has a menu item that can carry a label, control another part and open and close. Not found in this one: what it is for. |
| [MenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-menuitem.md) | bits-ui | Svelte | 72.6 | Both have a menu item that can take focus, be pressed, react to focus and show content. | Only this one has a menu item that can carry a label, control another part and open and close. Only MenuItem · bits-ui has a menu item that can respond to keys. Not found in this one: what it is for. |
| [MenuWithTransition](../rhodist-pilot-headlessui/playground-vue-menuwithtransition.md) | playground-vue | Vue | 60.6 | Both have a menu item that can take focus, be pressed, react to focus and show content. | Only this one can appear only sometimes, has a menu item that can carry a label, and has text in a menu item. Only MenuWithTransition has a menu that can track an active item, respond to keys and carry a label. Not found in either: what it is for. |
| [MenuWithTransitionAndPopper](../rhodist-pilot-headlessui/playground-vue-menuwithtransitionandpopper.md) | playground-vue | Vue | 60.6 | Both have a menu item that can take focus, be pressed, react to focus and show content. | Only this one can appear only sometimes, has a menu item that can carry a label, and has text in a menu item. Only MenuWithTransitionAndPopper has a menu that can track an active item, respond to keys and carry a label. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
