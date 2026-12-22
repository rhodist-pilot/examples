---
name: StackblitzDemoLayout
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/stackblitz-demo-layout.svelte
framework: Svelte
written or installed: written
owner: none
score: 64.76
findings:
  - changelog
  - component description
  - edge case coverage
  - element access
  - import hygiene
  - input documentation
  - ssr compatibility
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# StackblitzDemoLayout

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title StackblitzDemoLayout
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["StackblitzDemoLayout"]{1.0000, 1.0000, 0.8000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.2500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 8.7 KB of code from outside its repository, most of it from phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Button.Root"] --> c["StackblitzDemoLayout"]
  p1["Moon"] --> c
  p2["Sun"] --> c
```

## Similarity

```mermaid
quadrantChart
    title StackblitzDemoLayout
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    StackblitzDemoLayout: [0.93, 0.50] radius: 8, color: #1a7f37
    Anchor.Link: [0.43, 0.70]
    Menu.LinkItem: [0.41, 0.82]
    Footer: [0.41, 0.53]
    NzAnchorLink: [0.41, 0.67]
    CopyPageDropdown: [0.39, 0.45]
    Card: [0.38, 0.54]
    ContributorsList: [0.37, 0.49]
    A: [0.35, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Anchor.Link](../rhodist-pilot-ant-design/antd-anchor-link.md) | antd | React | 76.5 | Both have a link that can carry a label, open somewhere else and go somewhere. | Only this one has room for content in a main, an icon in a link and a main. Only Anchor.Link has a link that can be pressed and show content, and has room for content. Not found in this one: what it is for. |
| [Menu.LinkItem](../rhodist-pilot-spark-web/spark-ui-components-menu-linkitem.md) | @spark-ui/components | React | 84.1 | Both have a link that can open somewhere else and go somewhere, and have an icon in a link. | Only this one has a link that can carry a label, and has room for content in a main and a main. Only Menu.LinkItem has text that can show content, and has text in a link and room for content in text. Not found in this one: what it is for. |
| [Footer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-footer.md) | ng-zorro-antd | Angular | 66.8 | Both can carry a label and appear only sometimes, and have a link that can open somewhere else and go somewhere. | Only this one has an icon in a link, a link and a main. Only Footer has a link that can show content, and has text that can show content. Not found in this one: what it is for. |
| [NzAnchorLink](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) | ng-zorro-antd | Angular | 75.3 | Both have a link that can carry a label, open somewhere else and go somewhere. | Only this one has room for content in a main, an icon in a link and a main. Only NzAnchorLink has a link that can be pressed and show content, and has text that can show content. Not found in this one: what it is for. |
| [CopyPageDropdown](docs-copypagedropdown.md) | docs | Svelte | 61.6 | Both can show content, and have a link that can open somewhere else and go somewhere. | Only this one has a link that can carry a label, and has room for content in a main and an icon in a link. Not found in either: what it is for. |
| [Card](../rhodist-pilot-spark-web/spark-documentation-helpers-card-index-card.md) | spark | React | 66.9 | Both can appear only sometimes, and have a link that can open somewhere else and go somewhere. | Only this one has a link that can carry a label, and has room for content in a main and an icon in a link. Only Card has text that can show content, and has a separator in a link and room for content in a link. Not found in this one: what it is for. |
| [ContributorsList](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-contributorslist.md) | ng-zorro-antd | Angular | 64.0 | Both have a link that can open somewhere else and go somewhere. | Only this one has a link that can carry a label, and has room for content in a main and an icon in a link. Only ContributorsList has a link in a list and a list. Not found in this one: what it is for. |
| [A](docs-a.md) | docs | Svelte | 63.6 | Both can show content, and have a link that can open somewhere else and go somewhere. | Only this one has a link that can carry a label, and has room for content in a main and an icon in a link. Only A has a link that can show content, and has room for content in a link. Not found in this one: what it is for. |
