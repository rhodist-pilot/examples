---
name: NavigationMenuSubmenuViewportDemo
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/navigation-menu-submenu-viewport-demo.svelte
framework: Svelte
written or installed: written
owner: none
score: 53.5
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - import hygiene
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
rhodist version: source-28849daf2d67
---

# NavigationMenuSubmenuViewportDemo

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenuSubmenuViewportDemo
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["NavigationMenuSubmenuViewportDemo"]{1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.0000, 0.3750, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 6 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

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

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 109.0 KB of code from outside its repository, most of it from tailwind-merge, phosphor-svelte, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CaretDown"] --> c["NavigationMenuSubmenuViewportDemo"]
  p1["NavigationMenu.Content"] --> c
  p2["NavigationMenu.Indicator"] --> c
  p3["NavigationMenu.Item"] --> c
  p4["NavigationMenu.Link"] --> c
  p5["NavigationMenu.List"] --> c
  p6["NavigationMenu.Root"] --> c
  p7["NavigationMenu.Sub"] --> c
  p8["NavigationMenu.Trigger"] --> c
  p9["NavigationMenu.Viewport"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NavigationMenuSubmenuViewportDemo
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationMenuSubmenuViewportDemo: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuSubmenuDemo: [0.56, 0.50]
    NavigationMenuDemo: [0.56, 0.50]
    NavigationMenuDemoForceMount: [0.56, 0.50]
    NavigationMenuNoHoverDemo: [0.56, 0.50]
    NavigationMenuNoViewportDemo: [0.56, 0.50]
    NzComment: [0.55, 0.74]
    Card: [0.53, 0.97]
    NzCard: [0.53, 0.80]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavigationMenuSubmenuDemo](docs-navigationmenusubmenudemo.md) | docs | Svelte | 53.5 | Both have text that can show content, and have text in a list, text in a list item and a list item in a list. | Only NavigationMenuSubmenuDemo has a list item. Not found in either: what it is for. |
| [NavigationMenuDemo](docs-navigationmenudemo.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have text in a list item and a list item in a list. | Only this one has text in a list. Not found in either: what it is for. |
| [NavigationMenuDemoForceMount](docs-navigationmenudemoforcemount.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have text in a list item and a list item in a list. | Only this one has text in a list. Not found in either: what it is for. |
| [NavigationMenuNoHoverDemo](docs-navigationmenunohoverdemo.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have text in a list item and a list item in a list. | Only this one has text in a list. Not found in either: what it is for. |
| [NavigationMenuNoViewportDemo](docs-navigationmenunoviewportdemo.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have text in a list item and a list item in a list. | Only this one has text in a list. Not found in either: what it is for. |
| [NzComment](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcomment.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, have text that can show content, and have text in a list item and a list item in a list. | Only this one has text in a list. Only NzComment has room for content. Not found in either: what it is for. |
| [Card](../rhodist-pilot-ant-design/antd-card.md) | antd | React | 84.0 | Both can appear only sometimes, have text that can show content, and have text in a list item and a list item in a list. | Only this one has text in a list. Only Card has a heading and room for content. Not found in either: what it is for. |
| [NzCard](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcard.md) | ng-zorro-antd | Angular | 71.5 | Both can appear only sometimes, have text that can show content, and have text in a list item and a list item in a list. | Only this one has text in a list. Only NzCard has a heading and room for content. Not found in either: what it is for. |
