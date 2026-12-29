---
name: NzCard
repository: rhodist-pilot/ng-zorro-antd
source: components/card/card.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 71.52
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzCard

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCard
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzCard"]{1.0000, 0.9167, 0.0000, 0.4000, 0.5952, 0.9167, 1.0000, 0.8000, 0.3500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzBordered, nzLoading, nzHoverable, nzBodyStyle, nzCover, nzActions, nzType, nzSize, nzTitle, nzExtra. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 44.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 7.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzLoading. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-skeleton"] --> c["NzCard"]
```

## Similarity

```mermaid
quadrantChart
    title NzCard
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCard: [0.93, 0.50] radius: 8, color: #1a7f37
    Card: [0.59, 0.71]
    NzCountdown: [0.57, 0.52]
    NzStatistic: [0.57, 0.48]
    NzComment: [0.55, 0.44]
    NavigationMenuDemo: [0.54, 0.20]
    NavigationMenuDemoForceMount: [0.54, 0.20]
    NavigationMenuNoHoverDemo: [0.54, 0.20]
    NavigationMenuNoViewportDemo: [0.54, 0.20]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Card](../rhodist-pilot-ant-design/antd-card.md) | antd | React | 84.0 | Both have text that can show content, and have text in a list item, a list item in a list and a heading. | Not found in either: what it is for. |
| [NzCountdown](ng-zorro-antd-nzcountdown.md) | ng-zorro-antd | Angular | 72.5 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a heading. | Only this one has text in a list item. Not found in either: what it is for. |
| [NzStatistic](ng-zorro-antd-nzstatistic.md) | ng-zorro-antd | Angular | 70.5 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a heading. | Only this one has text in a list item. Not found in either: what it is for. |
| [NzComment](ng-zorro-antd-nzcomment.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, have text that can show content, and have text in a list item and a list item in a list. | Only this one has a heading. Not found in either: what it is for. |
| [NavigationMenuDemo](../rhodist-pilot-bits-ui/docs-navigationmenudemo.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have text in a list item and a list item in a list. | Only this one has a heading and room for content. Not found in either: what it is for. |
| [NavigationMenuDemoForceMount](../rhodist-pilot-bits-ui/docs-navigationmenudemoforcemount.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have text in a list item and a list item in a list. | Only this one has a heading and room for content. Not found in either: what it is for. |
| [NavigationMenuNoHoverDemo](../rhodist-pilot-bits-ui/docs-navigationmenunohoverdemo.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have text in a list item and a list item in a list. | Only this one has a heading and room for content. Not found in either: what it is for. |
| [NavigationMenuNoViewportDemo](../rhodist-pilot-bits-ui/docs-navigationmenunoviewportdemo.md) | docs | Svelte | 53.5 | Both can appear only sometimes, have text that can show content, and have text in a list item and a list item in a list. | Only this one has a heading and room for content. Not found in either: what it is for. |
