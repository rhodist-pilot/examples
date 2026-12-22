---
name: WaBreadcrumbItem
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/breadcrumb-item/breadcrumb-item.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 78.81
findings:
  - changelog
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - import hygiene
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
rhodist version: source-28849daf2d67
---

# WaBreadcrumbItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaBreadcrumbItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaBreadcrumbItem"]{1.0000, 1.0000, 0.8056, 0.2857, 0.8000, 0.1667, 0.9167, 0.5000, 1.0000, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: rel. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaBreadcrumbItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaBreadcrumbItem: [0.93, 0.50] radius: 8, color: #1a7f37
    SidebarNavMainItems: [0.63, 0.25]
    A: [0.59, 0.25]
    Card: [0.56, 0.30]
    Menu.LinkItem: [0.56, 0.59]
    GithubButton: [0.54, 0.33]
    NzAnchorLink: [0.52, 0.44]
    FooterItem: [0.51, 0.32]
    SidebarNavItems: [0.49, 0.25]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SidebarNavMainItems](../rhodist-pilot-bits-ui/docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both are links. Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has text that can be hidden, has a button that can show content, and has room for content in a link. Only SidebarNavMainItems has text in a link. |
| [A](../rhodist-pilot-bits-ui/docs-a.md) | docs | Svelte | 63.6 | Both are links. Both have a link that can open somewhere else, show content and go somewhere, and have room for content in a link. | Only this one has text that can be hidden and show content, and has a button that can show content. |
| [Card](../rhodist-pilot-spark-web/spark-documentation-helpers-card-index-card.md) | spark | React | 66.9 | Both are links. Both have a link that can open somewhere else and go somewhere, have text that can show content, and have room for content in a link. | Only this one has a link that can show content, has text that can be hidden, and has a button that can show content. Only Card has a separator in a link and text in a link. |
| [Menu.LinkItem](../rhodist-pilot-spark-web/spark-ui-components-menu-linkitem.md) | @spark-ui/components | React | 84.1 | Both are links. Both have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has a link that can show content, has text that can be hidden, and has a button that can show content. Only Menu.LinkItem has an icon that can show content, and has an icon in a link and text in a link. |
| [GithubButton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-githubbutton.md) | ng-zorro-antd | Angular | 68.6 | Both are links. Both have a link that can open somewhere else, show content and go somewhere, and have text that can be hidden. | Only this one has a button that can show content, has text that can show content, and has room for content in a link. Only GithubButton has a link that can be hidden and take focus. |
| [NzAnchorLink](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) | ng-zorro-antd | Angular | 75.3 | Both are links. Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has text that can be hidden, has a button that can show content, and has room for content in a link. Only NzAnchorLink has a link that can carry a label and be pressed, and has text in a link. |
| [FooterItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-footeritem.md) | ng-zorro-antd | Angular | 68.2 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has text that can be hidden, has a button that can show content, and has room for content in a link. Not found in FooterItem: what it is for. |
| [SidebarNavItems](../rhodist-pilot-bits-ui/docs-sidebarnavitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has text that can be hidden, has a button that can show content, and has room for content in a link. Only SidebarNavItems has text in a link. Not found in SidebarNavItems: what it is for. |
