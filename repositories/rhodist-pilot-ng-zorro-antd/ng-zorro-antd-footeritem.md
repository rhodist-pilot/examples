---
name: FooterItem
repository: rhodist-pilot/ng-zorro-antd
source: scripts/site/doc/app/footer/footer-item.component.ts
framework: Angular
written or installed: written
owner: none
score: 68.24
findings:
  - component description
  - edge case coverage
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
  - validated urls
very similar components: none
component version: 0.0.0-NOT-USED
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FooterItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FooterItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["FooterItem"]{1.0000, 1.0000, 0.8000, 0.0714, 0.0000, 1.0000, 0.9167, 1.0000, 0.6667, 0.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: icon, link, title, description. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `footer-item.component.ts:1`: Identifier 'Input' is imported but never used.

### Impact

```mermaid
flowchart LR
  c["FooterItem"] --> u0["Footer"]
```

**Components built on FooterItem**

- [Footer](ng-zorro-antd-footer.md)

## Similarity

```mermaid
quadrantChart
    title FooterItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FooterItem: [0.93, 0.50] radius: 8, color: #1a7f37
    SidebarNavItems: [0.68, 0.43]
    SidebarNavMainItems: [0.66, 0.43]
    A: [0.56, 0.42]
    Footer: [0.54, 0.48]
    Card: [0.53, 0.48]
    Menu.LinkItem: [0.52, 0.76]
    SidebarNav: [0.51, 0.37]
    WaBreadcrumbItem: [0.51, 0.68]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SidebarNavItems](../rhodist-pilot-bits-ui/docs-sidebarnavitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has room for content. Only SidebarNavItems has text in a link. Not found in either: what it is for. |
| [SidebarNavMainItems](../rhodist-pilot-bits-ui/docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has text and room for content. Only SidebarNavMainItems has text in a link. Not found in this one: what it is for. |
| [A](../rhodist-pilot-bits-ui/docs-a.md) | docs | Svelte | 63.6 | Both have a link that can open somewhere else, show content and go somewhere. | Only this one can appear only sometimes, and has text that can show content. Only A has room for content in a link. Not found in this one: what it is for. |
| [Footer](ng-zorro-antd-footer.md) | ng-zorro-antd | Angular | 66.8 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has a link, text and room for content. Only Footer can carry a label, and has text in a region. Not found in this one: what it is for. |
| [Card](../rhodist-pilot-spark-web/spark-documentation-helpers-card-index-card.md) | spark | React | 66.9 | Both have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has a link that can show content, and has text and room for content. Only Card has a separator in a link, room for content in a link and text in a link. Not found in this one: what it is for. |
| [Menu.LinkItem](../rhodist-pilot-spark-web/spark-ui-components-menu-linkitem.md) | @spark-ui/components | React | 84.1 | Both have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has a link that can show content, and has text and room for content. Only Menu.LinkItem has an icon in a link, text in a link and room for content in text. Not found in this one: what it is for. |
| [SidebarNav](../rhodist-pilot-bits-ui/docs-sidebarnav.md) | docs | Svelte | 60.7 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has a link, text and room for content. Only SidebarNav has a heading that can show content, and has a heading in a navigation and a link in a navigation. Not found in this one: what it is for. |
| [WaBreadcrumbItem](../rhodist-pilot-webawesome/awesome-me-webawesome-wabreadcrumbitem.md) | @awesome.me/webawesome | Lit | 78.8 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only WaBreadcrumbItem has text that can be hidden, has a button that can show content, and has room for content in a link. Not found in this one: what it is for. |
