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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 199399 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 38009 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 78.7 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 44. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 595 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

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
