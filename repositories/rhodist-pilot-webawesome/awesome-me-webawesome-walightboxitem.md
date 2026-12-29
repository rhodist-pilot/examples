---
name: WaLightboxItem
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/lightbox-item/lightbox-item.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 77.04
findings:
  - changelog
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - labels from page
  - no known vulnerabilities
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# WaLightboxItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaLightboxItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["WaLightboxItem"]{0.8636, 1.0000, 0.6944, 0.5000, 0.8000, 0.1667, 0.9167, 0.5000, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 126.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 25.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: alt, caption, sizes, src, srcset, thumbnail. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaLightboxItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaLightboxItem: [0.93, 0.50] radius: 8, color: #1a7f37
    ToolbarLink · bits-ui: [0.53, 0.29]
    NzAnchorLink: [0.42, 0.47]
    Link: [0.42, 0.49]
    GithubButton: [0.42, 0.36]
    NavigationMenuLink: [0.41, 0.42]
    WaBreadcrumbItem: [0.40, 0.53]
    ToolbarLink · radix-ui/react-toolbar: [0.38, 0.49]
    SidebarNavMainItems: [0.38, 0.28]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToolbarLink · bits-ui](../rhodist-pilot-bits-ui/bits-ui-toolbarlink.md) | bits-ui | Svelte | 64.7 | Both are links. Both have a link that can respond to keys, take focus, show content and go somewhere. | Only this one has a link that can open a popup and carry a label, and has text that can be hidden. Only ToolbarLink · bits-ui can appear only sometimes, and has room for content. |
| [NzAnchorLink](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) | ng-zorro-antd | Angular | 75.3 | Both are links. Both have a link that can carry a label, show content and go somewhere, and have text that can show content. | Only this one has a link that can open a popup, respond to keys and take focus. Only NzAnchorLink can appear only sometimes, and has a link that can open somewhere else and be pressed. |
| [Link](../rhodist-pilot-naive-ui/naive-ui-link.md) | naive-ui | Vue | 76.7 | Both are links. Both have a link that can carry a label, show content and go somewhere, and have room for content in a link. | Only this one has a link that can open a popup, respond to keys and take focus. Only Link has a link that can be pressed, and has room for content. |
| [GithubButton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-githubbutton.md) | ng-zorro-antd | Angular | 68.6 | Both are links. Both have a link that can take focus, show content and go somewhere, and have text that can be hidden. | Only this one has a link that can open a popup, respond to keys and carry a label. Only GithubButton has a link that can be hidden and open somewhere else. |
| [NavigationMenuLink](../rhodist-pilot-bits-ui/bits-ui-navigationmenulink.md) | bits-ui | Svelte | 72.0 | Both are links. Both have a link that can respond to keys, take focus, show content and go somewhere. | Only this one has a link that can open a popup and carry a label, and has text that can be hidden. Only NavigationMenuLink has a link that can react to focus, react to hover and mark the current item. |
| [WaBreadcrumbItem](awesome-me-webawesome-wabreadcrumbitem.md) | @awesome.me/webawesome | Lit | 78.8 | Both are links. Both have a link that can show content and go somewhere, and have text that can be hidden and show content. | Only this one has a link that can open a popup, respond to keys and carry a label. Only WaBreadcrumbItem can appear only sometimes, has a link that can open somewhere else, and has a button that can show content. |
| [ToolbarLink · @radix-ui/react-toolbar](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbarlink.md) | @radix-ui/react-toolbar | React | 76.3 | Both are links. Both have a link that can respond to keys, show content and go somewhere, and have text that can show content. | Only this one has a link that can open a popup, carry a label and take focus. Only ToolbarLink · @radix-ui/react-toolbar has text that can react to focus, respond to keys and take focus. |
| [SidebarNavMainItems](../rhodist-pilot-bits-ui/docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both are links. Both have a link that can show content and go somewhere, have text that can show content, and have text in a link. | Only this one has a link that can open a popup, respond to keys and carry a label. Only SidebarNavMainItems can appear only sometimes, and has a link that can open somewhere else. |
