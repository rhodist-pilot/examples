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
rhodist version: source-28849daf2d67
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

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title, children, icon, theme, popupClassName. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 351.6 KB of code from outside its repository, most of it from @rc-component/trigger, @rc-component/menu, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 34037 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 5602 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: title (slot), icon (slot). _Effort: large._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, boundary. _Effort: medium._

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
