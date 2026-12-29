---
name: Page
repository: rhodist-pilot/primitives
source: apps/ssr-testing/app/scroll-area/page.tsx
framework: React
written or installed: written
owner: none
score: 38.35
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few hardcoded values
  - few runtime dependencies
  - no known vulnerabilities
  - spacing tokens
  - state coverage
  - style overrides
  - test existence
  - theme compatibility
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Page

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Page
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Page"]{0.2743, 0.5000, 0.0000, 0.0000, 0.8571, 1.0000, 0.5000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 56 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. Update or replace them, critical ones first. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["LongContent"] --> c["Page"]
  p1["React.Fragment"] --> c
  p2["ScrollArea.Corner"] --> c
  p3["ScrollArea.Root"] --> c
  p4["ScrollArea.Scrollbar"] --> c
  p5["ScrollArea.Thumb"] --> c
  p6["ScrollArea.Viewport"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Page
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Page: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTableSelection: [0.13, 0.97]
    NavigationMenuDemo: [0.12, 0.75]
    NavigationMenuDemoForceMount: [0.12, 0.75]
    NavigationMenuNoHoverDemo: [0.12, 0.75]
    NavigationMenuNoViewportDemo: [0.12, 0.75]
    NzPaginationDefault: [0.11, 0.97]
    NzRate: [0.11, 0.97]
    Paragraph: [0.11, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTableSelection](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztableselection.md) | ng-zorro-antd | Angular | 68.3 | Both have a list item in a list, a list and text. | Only NzTableSelection has text that can change a value and hold a value, and has a list item that can be pressed. Not found in either: what it is for. |
| [NavigationMenuDemo](../rhodist-pilot-bits-ui/docs-navigationmenudemo.md) | docs | Svelte | 53.5 | Both have a list item in a list, a list and text. | Only NavigationMenuDemo can appear only sometimes, has text that can show content, and has text in a list item. Not found in either: what it is for. |
| [NavigationMenuDemoForceMount](../rhodist-pilot-bits-ui/docs-navigationmenudemoforcemount.md) | docs | Svelte | 53.5 | Both have a list item in a list, a list and text. | Only NavigationMenuDemoForceMount can appear only sometimes, has text that can show content, and has text in a list item. Not found in either: what it is for. |
| [NavigationMenuNoHoverDemo](../rhodist-pilot-bits-ui/docs-navigationmenunohoverdemo.md) | docs | Svelte | 53.5 | Both have a list item in a list, a list and text. | Only NavigationMenuNoHoverDemo can appear only sometimes, has text that can show content, and has text in a list item. Not found in either: what it is for. |
| [NavigationMenuNoViewportDemo](../rhodist-pilot-bits-ui/docs-navigationmenunoviewportdemo.md) | docs | Svelte | 53.5 | Both have a list item in a list, a list and text. | Only NavigationMenuNoViewportDemo can appear only sometimes, has text that can show content, and has text in a list item. Not found in either: what it is for. |
| [NzPaginationDefault](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpaginationdefault.md) | ng-zorro-antd | Angular | 67.0 | Both have a list item in a list and a list. | Only this one has text. Only NzPaginationDefault can appear only sometimes, and has a list item that can be disabled and show content. Not found in this one: what it is for. |
| [NzRate](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzrate.md) | ng-zorro-antd | Angular | 69.1 | Both have a list item in a list and a list. | Only this one has text. Only NzRate has a list that can react to hover, react to focus and take focus. Not found in this one: what it is for. |
| [Paragraph](../rhodist-pilot-ant-design/antd-paragraph.md) | antd | React | 71.7 | Both have a list item in a list and a list. | Only this one has text. Only Paragraph can appear only sometimes. Not found in this one: what it is for. |
