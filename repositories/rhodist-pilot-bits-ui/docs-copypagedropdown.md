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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 14.1 KB of code from outside its repository, most of it from phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
