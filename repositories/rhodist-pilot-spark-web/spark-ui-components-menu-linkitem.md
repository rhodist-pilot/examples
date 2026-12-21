---
name: Menu.LinkItem
repository: rhodist-pilot/spark-web
source: packages/components/src/menu/MenuLinkItem.tsx
framework: React
written or installed: written
owner: none
score: 84.13
findings:
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - validated urls
  - visual regression baseline
very similar components:
  - Card
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Menu.LinkItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Menu.LinkItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Menu.LinkItem"]{1.0000, 1.0000, 0.8333, 0.9375, 0.8000, 0.1667, 0.9167, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Icon"] --> c["Menu.LinkItem"]
  p1["Link"] --> c
  p2["MenuItem"] --> c
  c --> u0["A11yMenu"]
```

**Components built on Menu.LinkItem**

- [A11yMenu](spark-a11ymenu.md)

## Similarity

```mermaid
quadrantChart
    title Menu.LinkItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Menu.LinkItem: [0.93, 0.50] radius: 8, color: #1a7f37
    Card: [0.76, 0.21]
    SidebarNavMainItems: [0.71, 0.17]
    A: [0.59, 0.16]
    WaBreadcrumbItem: [0.56, 0.41]
    SidebarNavItems: [0.55, 0.17]
    NzAnchorLink: [0.55, 0.35]
    FooterItem: [0.52, 0.24]
    CopyPageDropdown: [0.51, 0.12]
```

The most similar is Card. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Card](spark-documentation-helpers-card-index-card.md) | spark | React | 66.9 | Both are links. Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has an icon that can show content, and has an icon in a link and room for content in text. Only Card has a separator in a link and room for content in a link. |
| [SidebarNavMainItems](../rhodist-pilot-bits-ui/docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both are links. Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has an icon that can show content, and has an icon in a link and room for content in text. Only SidebarNavMainItems has a link that can show content. |
| [A](../rhodist-pilot-bits-ui/docs-a.md) | docs | Svelte | 63.6 | Both are links. Both can show content, and have a link that can open somewhere else and go somewhere. | Only this one has text that can show content, and has an icon in a link and text in a link. Only A has a link that can show content, and has room for content in a link. |
| [WaBreadcrumbItem](../rhodist-pilot-webawesome/awesome-me-webawesome-wabreadcrumbitem.md) | @awesome.me/webawesome | Lit | 78.8 | Both are links. Both have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has an icon that can show content, and has an icon in a link and text in a link. Only WaBreadcrumbItem has a link that can show content, has text that can be hidden, and has a button that can show content. |
| [SidebarNavItems](../rhodist-pilot-bits-ui/docs-sidebarnavitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has an icon that can show content, and has an icon in a link and room for content in text. Only SidebarNavItems has a link that can show content, and has text. Not found in SidebarNavItems: what it is for. |
| [NzAnchorLink](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) | ng-zorro-antd | Angular | 75.3 | Both are links. Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has an icon that can show content, and has an icon in a link and room for content in text. Only NzAnchorLink has a link that can carry a label, be pressed and show content. |
| [FooterItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-footeritem.md) | ng-zorro-antd | Angular | 68.2 | Both have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has an icon in a link, text in a link and room for content in text. Only FooterItem has a link that can show content, and has text and room for content. Not found in FooterItem: what it is for. |
| [CopyPageDropdown](../rhodist-pilot-bits-ui/docs-copypagedropdown.md) | docs | Svelte | 61.6 | Both can show content, and have a link that can open somewhere else and go somewhere. | Only this one has text that can show content, and has an icon in a link and text in a link. Not found in CopyPageDropdown: what it is for. |
