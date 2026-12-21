---
name: Card
repository: rhodist-pilot/spark-web
source: documentation/helpers/Card/index.tsx
framework: React
written or installed: written
owner: none
score: 66.88
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - license compatibility
  - null tolerance
  - small dependency tree
  - state coverage
  - test existence
  - usage examples
  - usage guidance
  - validated urls
very similar components:
  - Menu.LinkItem
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Card

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Card
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Card"]{1.0000, 1.0000, 0.8750, 0.0714, 0.0000, 0.4286, 1.0000, 0.6486, 1.0000, 0.2500, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className, description, href, isExternalLink. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 3.4 KB of code from outside its repository, most of it from class-variance-authority, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Card
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Card: [0.93, 0.50] radius: 8, color: #1a7f37
    Menu.LinkItem: [0.76, 0.79]
    SidebarNavMainItems: [0.71, 0.45]
    A: [0.62, 0.45]
    WaBreadcrumbItem: [0.56, 0.70]
    SidebarNavItems: [0.55, 0.45]
    NzAnchorLink: [0.54, 0.64]
    FooterItem: [0.53, 0.52]
    CopyPageDropdown: [0.52, 0.41]
```

The most similar is Menu.LinkItem. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Menu.LinkItem](spark-ui-components-menu-linkitem.md) | @spark-ui/components | React | 84.1 | Both are links. Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has a separator in a link and room for content in a link. Only Menu.LinkItem has an icon that can show content, and has an icon in a link and room for content in text. |
| [SidebarNavMainItems](../rhodist-pilot-bits-ui/docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both are links. Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has a separator in a link and room for content in a link. Only SidebarNavMainItems has a link that can show content. |
| [A](../rhodist-pilot-bits-ui/docs-a.md) | docs | Svelte | 63.6 | Both are links. Both have a link that can open somewhere else and go somewhere, and have room for content in a link. | Only this one has text that can show content, and has a separator in a link and text in a link. Only A has a link that can show content. |
| [WaBreadcrumbItem](../rhodist-pilot-webawesome/awesome-me-webawesome-wabreadcrumbitem.md) | @awesome.me/webawesome | Lit | 78.8 | Both are links. Both have a link that can open somewhere else and go somewhere, have text that can show content, and have room for content in a link. | Only this one has a separator in a link and text in a link. Only WaBreadcrumbItem has a link that can show content, has text that can be hidden, and has a button that can show content. |
| [SidebarNavItems](../rhodist-pilot-bits-ui/docs-sidebarnavitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has a separator in a link and room for content in a link. Only SidebarNavItems has a link that can show content, and has text. Not found in SidebarNavItems: what it is for. |
| [NzAnchorLink](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) | ng-zorro-antd | Angular | 75.3 | Both are links. Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has a separator in a link and room for content in a link. Only NzAnchorLink has a link that can carry a label, be pressed and show content. |
| [FooterItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-footeritem.md) | ng-zorro-antd | Angular | 68.2 | Both have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has a separator in a link, room for content in a link and text in a link. Only FooterItem has a link that can show content, and has text and room for content. Not found in FooterItem: what it is for. |
| [CopyPageDropdown](../rhodist-pilot-bits-ui/docs-copypagedropdown.md) | docs | Svelte | 61.6 | Both can show content, and have a link that can open somewhere else and go somewhere. | Only this one has text that can show content, and has a separator in a link and room for content in a link. Not found in CopyPageDropdown: what it is for. |
