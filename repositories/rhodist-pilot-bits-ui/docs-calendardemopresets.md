---
name: CalendarDemoPresets
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/calendar-demo-presets.svelte
framework: Svelte
written or installed: written
owner: none
score: 54.12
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
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# CalendarDemoPresets

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CalendarDemoPresets
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CalendarDemoPresets"]{1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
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
- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 83.5 KB of code from outside its repository, most of it from @internationalized/date, phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Button.Root"] --> c["CalendarDemoPresets"]
  p1["Calendar.Cell"] --> c
  p2["Calendar.Day"] --> c
  p3["Calendar.Grid"] --> c
  p4["Calendar.GridBody"] --> c
  p5["Calendar.GridHead"] --> c
  p6["Calendar.GridRow"] --> c
  p7["Calendar.HeadCell"] --> c
  p8["Calendar.Header"] --> c
  p9["Calendar.Heading"] --> c
  p10["6 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title CalendarDemoPresets
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CalendarDemoPresets: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionDemoTransitions: [0.39, 0.50]
    SliderDemoCustomSteps: [0.39, 0.51]
    SliderDemoThumbLabels: [0.39, 0.51]
    SliderDemoTickLabels: [0.39, 0.51]
    SliderInAccordionTest: [0.39, 0.69]
    Callout: [0.36, 0.59]
    Menu: [0.36, 0.39]
    NzSpace: [0.36, 0.73]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionDemoTransitions](docs-accordiondemotransitions.md) | docs | Svelte | 54.1 | Both can appear only sometimes and show content, and have text. | Not found in either: what it is for. |
| [SliderDemoCustomSteps](docs-sliderdemocustomsteps.md) | docs | Svelte | 54.9 | Both can appear only sometimes and show content, and have text. | Not found in either: what it is for. |
| [SliderDemoThumbLabels](docs-sliderdemothumblabels.md) | docs | Svelte | 54.9 | Both can appear only sometimes and show content, and have text. | Not found in either: what it is for. |
| [SliderDemoTickLabels](docs-sliderdemoticklabels.md) | docs | Svelte | 54.9 | Both can appear only sometimes and show content, and have text. | Not found in either: what it is for. |
| [SliderInAccordionTest](tests-sliderinaccordiontest.md) | tests | Svelte | 65.5 | Both can appear only sometimes and show content, and have text. | Not found in either: what it is for. |
| [Callout](docs-callout.md) | docs | Svelte | 59.6 | Both can appear only sometimes and show content, and have text. | Only Callout has room for content. Not found in either: what it is for. |
| [Menu](../rhodist-pilot-naive-ui/naive-ui-menu.md) | naive-ui | Vue | 47.3 | Both can appear only sometimes and show content, and have text. | Only Menu has room for content. Not found in either: what it is for. |
| [NzSpace](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzspace.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes and show content, and have text. | Only NzSpace has room for content. Not found in either: what it is for. |
