---
name: TagList
repository: rhodist-pilot/known-components
source: feature-swiftui-module/Sources/AcmeTag/TagList.swift
framework: SwiftUI
written or installed: written
owner: none
score: 61.68
findings:
  - accessibility tests
  - changelog
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few hardcoded values
  - pluralization
  - spacing tokens
  - style overrides
  - theme compatibility
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: unknown
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TagList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TagList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TagList"]{0.2743, 1.0000, 0.7500, 0.4000, 1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Tag"] --> c["TagList"]
```

## Similarity

```mermaid
quadrantChart
    title TagList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TagList: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuSubmenuViewportDemo: [0.51, 0.36]
    NavigationMenuSubmenuDemo: [0.50, 0.36]
    NavigationMenuDemo: [0.48, 0.36]
    NavigationMenuDemoForceMount: [0.48, 0.36]
    NavigationMenuNoHoverDemo: [0.48, 0.36]
    NavigationMenuNoViewportDemo: [0.48, 0.36]
    NzComment: [0.48, 0.61]
    NzCountdown: [0.48, 0.68]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavigationMenuSubmenuViewportDemo](../rhodist-pilot-bits-ui/docs-navigationmenusubmenuviewportdemo.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have text in a list and a list. | Only NavigationMenuSubmenuViewportDemo has text in a list item, a list item in a list and text. Not found in NavigationMenuSubmenuViewportDemo: what it is for. |
| [NavigationMenuSubmenuDemo](../rhodist-pilot-bits-ui/docs-navigationmenusubmenudemo.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have text in a list and a list. | Only NavigationMenuSubmenuDemo has a list item, text in a list item and a list item in a list. Not found in NavigationMenuSubmenuDemo: what it is for. |
| [NavigationMenuDemo](../rhodist-pilot-bits-ui/docs-navigationmenudemo.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have a list. | Only this one has text in a list. Only NavigationMenuDemo has text in a list item, a list item in a list and text. Not found in NavigationMenuDemo: what it is for. |
| [NavigationMenuDemoForceMount](../rhodist-pilot-bits-ui/docs-navigationmenudemoforcemount.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have a list. | Only this one has text in a list. Only NavigationMenuDemoForceMount has text in a list item, a list item in a list and text. Not found in NavigationMenuDemoForceMount: what it is for. |
| [NavigationMenuNoHoverDemo](../rhodist-pilot-bits-ui/docs-navigationmenunohoverdemo.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have a list. | Only this one has text in a list. Only NavigationMenuNoHoverDemo has text in a list item, a list item in a list and text. Not found in NavigationMenuNoHoverDemo: what it is for. |
| [NavigationMenuNoViewportDemo](../rhodist-pilot-bits-ui/docs-navigationmenunoviewportdemo.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have a list. | Only this one has text in a list. Only NavigationMenuNoViewportDemo has text in a list item, a list item in a list and text. Not found in NavigationMenuNoViewportDemo: what it is for. |
| [NzComment](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcomment.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, have text that can show content, and have a list. | Only this one has text in a list. Only NzComment has text in a list item, a list item in a list and text. Not found in NzComment: what it is for. |
| [NzCountdown](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcountdown.md) | ng-zorro-antd | Angular | 72.5 | Both can appear only sometimes, have text that can show content, and have a list. | Only this one has text in a list. Only NzCountdown has a list item in a list, a heading and text. Not found in NzCountdown: what it is for. |
