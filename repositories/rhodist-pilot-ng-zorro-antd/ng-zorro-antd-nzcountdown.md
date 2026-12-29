---
name: NzCountdown
repository: rhodist-pilot/ng-zorro-antd
source: components/statistic/countdown.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 72.53
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input documentation
  - interaction tests
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzCountdown

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCountdown
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzCountdown"]{1.0000, 1.0000, 0.0000, 0.3077, 0.5952, 0.9167, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzFormat, onNzCountdownFinish. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 66.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 8.8 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-statistic"] --> c["NzCountdown"]
```

## Similarity

```mermaid
quadrantChart
    title NzCountdown
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCountdown: [0.93, 0.50] radius: 8, color: #1a7f37
    NzStatistic: [0.58, 0.47]
    Card: [0.57, 0.69]
    NzCard: [0.57, 0.48]
    NzComment: [0.53, 0.43]
    NavigationMenuDemo: [0.52, 0.18]
    NavigationMenuDemoForceMount: [0.52, 0.18]
    NavigationMenuNoHoverDemo: [0.52, 0.18]
    NavigationMenuNoViewportDemo: [0.52, 0.18]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzStatistic](ng-zorro-antd-nzstatistic.md) | ng-zorro-antd | Angular | 70.5 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a heading. | Not found in either: what it is for. |
| [Card](../rhodist-pilot-ant-design/antd-card.md) | antd | React | 84.0 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a heading. | Only Card has text in a list item. Not found in either: what it is for. |
| [NzCard](ng-zorro-antd-nzcard.md) | ng-zorro-antd | Angular | 71.5 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a heading. | Only NzCard has text in a list item. Not found in either: what it is for. |
| [NzComment](ng-zorro-antd-nzcomment.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a list. | Only this one has a heading. Only NzComment has text in a list item. Not found in either: what it is for. |
| [NavigationMenuDemo](../rhodist-pilot-bits-ui/docs-navigationmenudemo.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a list. | Only this one has a heading and room for content. Only NavigationMenuDemo has text in a list item. Not found in either: what it is for. |
| [NavigationMenuDemoForceMount](../rhodist-pilot-bits-ui/docs-navigationmenudemoforcemount.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a list. | Only this one has a heading and room for content. Only NavigationMenuDemoForceMount has text in a list item. Not found in either: what it is for. |
| [NavigationMenuNoHoverDemo](../rhodist-pilot-bits-ui/docs-navigationmenunohoverdemo.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a list. | Only this one has a heading and room for content. Only NavigationMenuNoHoverDemo has text in a list item. Not found in either: what it is for. |
| [NavigationMenuNoViewportDemo](../rhodist-pilot-bits-ui/docs-navigationmenunoviewportdemo.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a list. | Only this one has a heading and room for content. Only NavigationMenuNoViewportDemo has text in a list item. Not found in either: what it is for. |
