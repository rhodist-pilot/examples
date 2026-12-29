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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: icon, link, title, description. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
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
