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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 6 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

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

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 109.0 KB of code from outside its repository, mostly from tailwind-merge, phosphor-svelte, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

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
