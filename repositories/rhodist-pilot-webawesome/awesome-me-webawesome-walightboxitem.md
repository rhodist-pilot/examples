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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 126384 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 25046 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: alt, caption, sizes, src, srcset, thumbnail. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
    ToolbarLink · radix-ui/react-toolbar: [0.38, 0.47]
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
| [ToolbarLink · @radix-ui/react-toolbar](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbarlink.md) | @radix-ui/react-toolbar | React | 75.5 | Both are links. Both have a link that can respond to keys, show content and go somewhere, and have text that can show content. | Only this one has a link that can open a popup, carry a label and take focus. Only ToolbarLink · @radix-ui/react-toolbar has text that can react to focus, respond to keys and take focus. |
| [SidebarNavMainItems](../rhodist-pilot-bits-ui/docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both are links. Both have a link that can show content and go somewhere, have text that can show content, and have text in a link. | Only this one has a link that can open a popup, respond to keys and carry a label. Only SidebarNavMainItems can appear only sometimes, and has a link that can open somewhere else. |
