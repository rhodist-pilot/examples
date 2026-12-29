---
name: CopyPageDropdown
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/copy-page-dropdown.svelte
framework: Svelte
written or installed: written
owner: none
score: 61.62
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - import hygiene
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

# CopyPageDropdown

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CopyPageDropdown
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["CopyPageDropdown"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.3750, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 14.1 KB of code from outside its repository, mostly from phosphor-svelte. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CaretDown"] --> c["CopyPageDropdown"]
  p1["DropdownMenu.Content"] --> c
  p2["DropdownMenu.Item"] --> c
  p3["DropdownMenu.Portal"] --> c
  p4["DropdownMenu.Root"] --> c
  p5["DropdownMenu.Trigger"] --> c
  c --> u0["DocPageHeader"]
```

**Components built on CopyPageDropdown**

- [DocPageHeader](docs-docpageheader.md)

## Similarity

```mermaid
quadrantChart
    title CopyPageDropdown
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CopyPageDropdown: [0.93, 0.50] radius: 8, color: #1a7f37
    ContributorsList: [0.59, 0.54]
    A: [0.56, 0.53]
    Card: [0.52, 0.59]
    Menu.LinkItem: [0.51, 0.88]
    SidebarNavMainItems: [0.48, 0.54]
    FooterItem: [0.48, 0.61]
    SidebarNavItems: [0.47, 0.54]
    ComponentMeta: [0.46, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContributorsList](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-contributorslist.md) | ng-zorro-antd | Angular | 64.0 | Both have a link that can open somewhere else and go somewhere. | Only this one can show content, and has a link. Only ContributorsList has a link in a list and a list. Not found in this one: what it is for. |
| [A](docs-a.md) | docs | Svelte | 63.6 | Both can show content, and have a link that can open somewhere else and go somewhere. | Only A has a link that can show content, and has room for content in a link. Not found in this one: what it is for. |
| [Card](../rhodist-pilot-spark-web/spark-documentation-helpers-card-index-card.md) | spark | React | 66.9 | Both can show content, and have a link that can open somewhere else and go somewhere. | Only Card has text that can show content, and has a separator in a link and room for content in a link. Not found in this one: what it is for. |
| [Menu.LinkItem](../rhodist-pilot-spark-web/spark-ui-components-menu-linkitem.md) | @spark-ui/components | React | 84.1 | Both can show content, and have a link that can open somewhere else and go somewhere. | Only Menu.LinkItem has text that can show content, and has an icon in a link and text in a link. Not found in this one: what it is for. |
| [SidebarNavMainItems](docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both can show content, and have a link that can open somewhere else and go somewhere. | Only SidebarNavMainItems has a link that can show content, has text that can show content, and has text in a link. Not found in this one: what it is for. |
| [FooterItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-footeritem.md) | ng-zorro-antd | Angular | 68.2 | Both can show content, and have a link that can open somewhere else and go somewhere. | Only FooterItem can appear only sometimes, has a link that can show content, and has text that can show content. Not found in either: what it is for. |
| [SidebarNavItems](docs-sidebarnavitems.md) | docs | Svelte | 64.1 | Both can show content, and have a link that can open somewhere else and go somewhere. | Only SidebarNavItems has a link that can show content, has text that can show content, and has text in a link. Not found in either: what it is for. |
| [ComponentMeta](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-componentmeta.md) | ng-zorro-antd | Angular | 53.8 | Both can show content, and have a link that can open somewhere else and go somewhere. | Only ComponentMeta has a button that can be pressed, has text that can show content, and has text in a link. Not found in either: what it is for. |
