---
name: SubMenu
repository: react-component/menu
source: es/SubMenu/index.js
framework: React
written or installed: installed
author: yiminghe@gmail.com, hualei5280@gmail.com
score: 73.63
findings:
  - component description
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
  - tree shakability
very similar components: none
component version: 1.6.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SubMenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SubMenu
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SubMenu"]{1.0000, 1.0000, 0.6964, 0.0000, 0.5238, 0.7500, 1.0000, 0.8000, 0.1600, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: classNames, styles, title, itemTitle, children, internalPopupClose, eventKey, warnKey, type, disabled, rootClassName, itemIcon, expandIcon, onMouseEnter, onMouseLeave, popupClassName, popupOffset, popupStyle, popupRender, onClick, onTitleClick, onTitleMouseEnter, onTitleMouseLeave, style, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 17 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 178.3 KB of code from outside its repository, mostly from @rc-component/trigger, @rc-component/util, @rc-component/motion. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: title (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Complexity.** One function has 32 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `index.js:1`: '\_extends' is a function.
  - `index.js:221`: React Hook useMemo has missing dependencies: 'menuClassNames', and 'styles'
  - `index.js:313`: React Hook useEffect has missing dependencies: 'eventKey', and 'measure'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Icon"] --> c["SubMenu"]
  p1["InlineSubMenuList"] --> c
  p2["InternalSubMenu"] --> c
  p3["MenuContextProvider"] --> c
  p4["Overflow.Item"] --> c
  p5["PathTrackerContext.Provider"] --> c
  p6["PopupTrigger"] --> c
  c --> u0["Menu.SubMenu"]
```

**Components built on SubMenu**

- [Menu.SubMenu](../rhodist-pilot-ant-design/antd-menu-submenu.md)

## Similarity

```mermaid
quadrantChart
    title SubMenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SubMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    Menu.SubMenu: [0.71, 0.52]
    MenubarTrigger · bits-ui: [0.54, 0.45]
    MenuSubTrigger: [0.54, 0.48]
    MenubarTrigger · radix-ui/react-menubar: [0.42, 0.60]
    MenuItem · headlessui/vue: [0.33, 0.67]
    MenuItem · bits-ui: [0.33, 0.48]
    MenuWithTransition: [0.31, 0.28]
    MenuWithTransitionAndPopper: [0.31, 0.28]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Menu.SubMenu](../rhodist-pilot-ant-design/antd-menu-submenu.md) | antd | React | 74.8 | Both have a menu item that can carry a label, control another part, open and close and open a popup. | Not found in either: what it is for. |
| [MenubarTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-menubartrigger.md) | bits-ui | Svelte | 70.7 | Both have a menu item that can control another part, open and close, open a popup and take focus. | Only this one has a menu item that can carry a label, and has text in a menu item. Only MenubarTrigger · bits-ui has a menu item that can respond to keys. Not found in either: what it is for. |
| [MenuSubTrigger](../rhodist-pilot-bits-ui/bits-ui-menusubtrigger.md) | bits-ui | Svelte | 72.2 | Both have a menu item that can control another part, open and close, open a popup and take focus. | Only this one has a menu item that can carry a label, and has text in a menu item. Only MenuSubTrigger has a menu item that can respond to keys. Not found in either: what it is for. |
| [MenubarTrigger · @radix-ui/react-menubar](../rhodist-pilot-primitives/radix-ui-react-menubar-menubartrigger.md) | @radix-ui/react-menubar | React | 79.5 | Both have a menu item that can control another part, open and close, open a popup and be pressed. | Only this one has a menu item that can carry a label and take focus, and has text in a menu item. Only MenubarTrigger · @radix-ui/react-menubar has a menu item that can respond to keys, and has text that can react to focus and respond to keys. Not found in this one: what it is for. |
| [MenuItem · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-menuitem.md) | @headlessui/vue | Vue | 83.6 | Both have a menu item that can take focus, be pressed, react to focus and show content. | Only this one has a menu item that can carry a label, control another part and open and close. Not found in this one: what it is for. |
| [MenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-menuitem.md) | bits-ui | Svelte | 72.6 | Both have a menu item that can take focus, be pressed, react to focus and show content. | Only this one has a menu item that can carry a label, control another part and open and close. Only MenuItem · bits-ui has a menu item that can respond to keys. Not found in this one: what it is for. |
| [MenuWithTransition](../rhodist-pilot-headlessui/playground-vue-menuwithtransition.md) | playground-vue | Vue | 60.6 | Both have a menu item that can take focus, be pressed, react to focus and show content. | Only this one can appear only sometimes, has a menu item that can carry a label, and has text in a menu item. Only MenuWithTransition has a menu that can track an active item, respond to keys and carry a label. Not found in either: what it is for. |
| [MenuWithTransitionAndPopper](../rhodist-pilot-headlessui/playground-vue-menuwithtransitionandpopper.md) | playground-vue | Vue | 60.6 | Both have a menu item that can take focus, be pressed, react to focus and show content. | Only this one can appear only sometimes, has a menu item that can carry a label, and has text in a menu item. Only MenuWithTransitionAndPopper has a menu that can track an active item, respond to keys and carry a label. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
