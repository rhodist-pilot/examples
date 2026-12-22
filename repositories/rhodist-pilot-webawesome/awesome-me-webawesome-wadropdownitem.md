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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 141404 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 27678 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: active, size. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 16. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 307 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### API Design

- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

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
