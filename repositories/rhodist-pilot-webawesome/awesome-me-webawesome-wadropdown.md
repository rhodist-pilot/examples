---
name: WaDropdown
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/dropdown/dropdown.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 73.25
findings:
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - loading state handling
  - no known vulnerabilities
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# WaDropdown

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaDropdown
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaDropdown"]{1.0000, 1.0000, 1.0000, 0.2857, 0.7400, 0.1667, 0.5847, 0.5000, 0.5000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 199.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 38.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 78.7 KB of code from outside its repository, mostly from @floating-ui/core, @floating-ui/dom, @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 44 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 595 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaDropdown
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaDropdown: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuList: [0.59, 0.75]
    SubMenuList: [0.37, 0.56]
    MenuItems: [0.36, 0.69]
    Menu · fixture/feature-barrel-compound: [0.36, 0.63]
    Menu · rc-component/menu: [0.34, 0.50]
    MenuFilterList: [0.31, 0.61]
    ContextMenuSubContent: [0.31, 0.46]
    DropdownMenuSubContent: [0.31, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuList](../mui-base-ui/base-ui-react-menulist.md) | @base-ui/react | React | 88.3 | Both are menus. Both have a menu that can run in a set direction, take focus and show content. | Only this one has a menu that can be pressed, and has room for content in a menu and room for content. Only MenuList has a menu that can carry a label. |
| [SubMenuList](../react-component-menu/rc-component-menu-submenulist.md) | @rc-component/menu | React | 76.8 | Both are menus. Both have a menu that can show content, and have room for content in a menu. | Only this one has a menu that can be pressed, run in a set direction and take focus. |
| [MenuItems](../rhodist-pilot-headlessui/headlessui-vue-menuitems.md) | @headlessui/vue | Vue | 84.4 | Both are menus. Both have a menu that can take focus and show content. | Only this one has a menu that can be pressed and run in a set direction, and has room for content in a menu. Only MenuItems has a menu that can track an active item, respond to keys and carry a label. |
| [Menu · @fixture/feature-barrel-compound](../rhodist-pilot-known-components/fixture-feature-barrel-compound-menu.md) | @fixture/feature-barrel-compound | React | 80.9 | Both are menus. Both have a menu that can show content, and have room for content in a menu. | Only this one has a menu that can be pressed, run in a set direction and take focus. Only Menu · @fixture/feature-barrel-compound can appear only sometimes, and has a menu that can carry a label. |
| [Menu · @rc-component/menu](../react-component-menu/rc-component-menu-menu.md) | @rc-component/menu | React | 73.2 | Both are menus. Both can show content, and have a menu that can take focus. | Only this one has a menu that can be pressed, run in a set direction and show content. Only Menu · @rc-component/menu can be hidden, and has a menu that can respond to keys. |
| [MenuFilterList](../mui-base-ui/base-ui-react-menufilterlist.md) | @base-ui/react | React | 80.1 | Both are menus. Both can take focus and be pressed, and have a menu that can show content. | Only this one has a menu that can run in a set direction, and has room for content in a menu. Only MenuFilterList can react to focus and react to hover. |
| [ContextMenuSubContent](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenusubcontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menus. Both can take focus and be pressed, and have a menu that can show content. | Only this one has a menu that can run in a set direction, and has room for content in a menu. Only ContextMenuSubContent can react to focus, respond to keys and appear only sometimes. |
| [DropdownMenuSubContent](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenusubcontent.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menus. Both can take focus and be pressed, and have a menu that can show content. | Only this one has a menu that can run in a set direction, and has room for content in a menu. Only DropdownMenuSubContent can react to focus, respond to keys and appear only sometimes. |
