---
name: SidebarNavItems
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/navigation/sidebar-nav-items.svelte
framework: Svelte
written or installed: written
owner: none
score: 64.11
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - import hygiene
  - input documentation
  - pluralization
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
  - validated urls
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SidebarNavItems

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SidebarNavItems
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SidebarNavItems"]{1.0000, 1.0000, 0.8000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.5000, 0.3750, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: items. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 106.5 KB of code from outside its repository, mostly from tailwind-merge, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SidebarNavItems"] --> u0["SidebarNav"]
```

**Components built on SidebarNavItems**

- [SidebarNav](docs-sidebarnav.md)

## Similarity

```mermaid
quadrantChart
    title SidebarNavItems
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SidebarNavItems: [0.93, 0.50] radius: 8, color: #1a7f37
    SidebarNavMainItems: [0.71, 0.50]
    FooterItem: [0.68, 0.57]
    A: [0.56, 0.49]
    Card: [0.55, 0.55]
    Menu.LinkItem: [0.55, 0.83]
    Footer: [0.54, 0.55]
    SidebarNav: [0.52, 0.44]
    NzAnchorLink: [0.49, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SidebarNavMainItems](docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has text. Not found in this one: what it is for. |
| [FooterItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-footeritem.md) | ng-zorro-antd | Angular | 68.2 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has text in a link. Only FooterItem has room for content. Not found in either: what it is for. |
| [A](docs-a.md) | docs | Svelte | 63.6 | Both have a link that can open somewhere else, show content and go somewhere. | Only this one can appear only sometimes, has text that can show content, and has text in a link. Only A has room for content in a link. Not found in this one: what it is for. |
| [Card](../rhodist-pilot-spark-web/spark-documentation-helpers-card-index-card.md) | spark | React | 66.9 | Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has a link that can show content, and has text. Only Card has a separator in a link and room for content in a link. Not found in this one: what it is for. |
| [Menu.LinkItem](../rhodist-pilot-spark-web/spark-ui-components-menu-linkitem.md) | @spark-ui/components | React | 84.1 | Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has a link that can show content, and has text. Only Menu.LinkItem has an icon that can show content, and has an icon in a link and room for content in text. Not found in this one: what it is for. |
| [Footer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-footer.md) | ng-zorro-antd | Angular | 66.8 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has a link and text. Only Footer can carry a label, and has text in a region. Not found in this one: what it is for. |
| [SidebarNav](docs-sidebarnav.md) | docs | Svelte | 60.7 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has a link and text. Only SidebarNav has a heading that can show content, and has a heading in a navigation and a link in a navigation. Not found in this one: what it is for. |
| [NzAnchorLink](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) | ng-zorro-antd | Angular | 75.3 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has text. Only NzAnchorLink has a link that can carry a label and be pressed, and has room for content. Not found in this one: what it is for. |
