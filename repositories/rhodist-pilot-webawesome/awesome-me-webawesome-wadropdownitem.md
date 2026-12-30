---
name: WaDropdownItem
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/dropdown-item/dropdown-item.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 74.12
findings:
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - focus management
  - import hygiene
  - input documentation
  - loading state handling
  - no known vulnerabilities
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# WaDropdownItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaDropdownItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaDropdownItem"]{0.9744, 1.0000, 0.9333, 0.2449, 0.8000, 0.1667, 0.8397, 0.5000, 0.5000, 0.6250, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 141.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 27.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: active, size. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 16 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 307 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### API Design

- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaDropdownItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaDropdownItem: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuItem · bits-ui: [0.35, 0.47]
    MenuItem · headlessui/vue: [0.34, 0.66]
    MenuItem · fixture/feature-barrel-compound: [0.33, 0.54]
    MenubarTrigger: [0.32, 0.59]
    NzAutocompleteOption: [0.31, 0.54]
    ContextMenuItem: [0.29, 0.44]
    ContextMenuSubTrigger: [0.29, 0.44]
    DropdownMenuItem: [0.29, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-menuitem.md) | bits-ui | Svelte | 72.6 | Both are menu items. Both have a menu item that can take focus, be pressed, react to hover and show content. | Only this one has a menu that can be hidden, has a menu item that can be on or off, and has a link that can download a file. Only MenuItem · bits-ui has a menu item that can respond to keys and react to focus, and has room for content. |
| [MenuItem · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-menuitem.md) | @headlessui/vue | Vue | 83.6 | Both are menu items. Both have a menu item that can take focus, be pressed, react to hover and show content. | Only this one has a menu that can be hidden, has a menu item that can be on or off, and has a link that can download a file. Only MenuItem · @headlessui/vue has a menu item that can react to focus. |
| [MenuItem · @fixture/feature-barrel-compound](../rhodist-pilot-known-components/fixture-feature-barrel-compound-menuitem.md) | @fixture/feature-barrel-compound | React | 76.2 | Both are menu items. Both have a menu item that can take focus, be pressed, show content and be disabled. | Only this one has a menu that can be hidden, has a menu item that can be on or off, and has a link that can download a file. |
| [MenubarTrigger](../rhodist-pilot-primitives/radix-ui-react-menubar-menubartrigger.md) | @radix-ui/react-menubar | React | 79.5 | Both are menu items. Both have a menu item that can open a popup, be pressed, react to hover and show content. | Only this one has a menu that can be hidden, has a menu item that can be on or off, and has a link that can download a file. Only MenubarTrigger has a menu item that can respond to keys, control another part and open and close. |
| [NzAutocompleteOption](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzautocompleteoption.md) | ng-zorro-antd | Angular | 76.3 | Both are menu items. Both have a menu item that can be pressed, react to hover and be disabled, and have room for content in a menu item. | Only this one has a menu that can be hidden, has a menu item that can be on or off, and has a link that can download a file. Only NzAutocompleteOption has a menu item that can be selected. |
| [ContextMenuItem](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu items. Both have a menu item that can react to hover, show content and be disabled, and have text that can show content. | Only this one has a menu that can be hidden, has a menu item that can be on or off, and has a link that can download a file. Only ContextMenuItem has a menu item that can react to focus, and has text that can react to focus and respond to keys. |
| [ContextMenuSubTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenusubtrigger.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu items. Both have a menu item that can react to hover, show content and be disabled, and have text that can show content. | Only this one has a menu that can be hidden, has a menu item that can be on or off, and has a link that can download a file. Only ContextMenuSubTrigger has a menu item that can react to focus, and has text that can react to focus and respond to keys. |
| [DropdownMenuItem](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu items. Both have a menu item that can react to hover, show content and be disabled, and have text that can show content. | Only this one has a menu that can be hidden, has a menu item that can be on or off, and has a link that can download a file. Only DropdownMenuItem has a menu item that can react to focus, and has text that can react to focus and respond to keys. |
