---
name: QuarterTable
repository: rhodist-pilot/ng-zorro-antd
source: components/date-picker/lib/quarter-table.component.ts
framework: Angular
written or installed: written
owner: none
score: 69.15
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - interaction tests
  - labels from page
  - pluralization
  - simple functions
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - DateTable
  - DecadeTable
  - MonthTable
  - YearTable
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# QuarterTable

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title QuarterTable
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["QuarterTable"]{0.8333, 1.0000, 1.0000, 0.0000, 0.3077, 0.5952, 0.8792, 1.0000, 0.8000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 58489 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title QuarterTable
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    QuarterTable: [0.93, 0.50] radius: 8, color: #1a7f37
    DateTable: [0.91, 0.47]
    DecadeTable: [0.91, 0.51]
    MonthTable: [0.91, 0.50]
    YearTable: [0.91, 0.50]
    CalendarCell: [0.26, 0.50]
    RangeCalendarCell: [0.26, 0.50]
    CalendarGrid: [0.21, 0.42]
    RefOptionList: [0.20, 0.46]
```

The most similar is DateTable. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DateTable](ng-zorro-antd-datetable.md) | ng-zorro-antd | Angular | 67.2 | Both are grids. Both have a grid cell that can react to hover, carry a label and be pressed, and have a column header that can carry a label. | — |
| [DecadeTable](ng-zorro-antd-decadetable.md) | ng-zorro-antd | Angular | 69.5 | Both are grids. Both have a grid cell that can react to hover, carry a label and be pressed, and have a column header that can carry a label. | — |
| [MonthTable](ng-zorro-antd-monthtable.md) | ng-zorro-antd | Angular | 69.2 | Both are grids. Both have a grid cell that can react to hover, carry a label and be pressed, and have a column header that can carry a label. | — |
| [YearTable](ng-zorro-antd-yeartable.md) | ng-zorro-antd | Angular | 69.2 | Both are grids. Both have a grid cell that can react to hover, carry a label and be pressed, and have a column header that can carry a label. | — |
| [CalendarCell](../rhodist-pilot-bits-ui/bits-ui-calendarcell.md) | bits-ui | Svelte | 69.1 | Both have a grid cell that can show content, be disabled and be selected. | This one is a grid and CalendarCell is a grid cell. Only this one has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. Only CalendarCell has room for content in a grid cell and room for content. |
| [RangeCalendarCell](../rhodist-pilot-bits-ui/bits-ui-rangecalendarcell.md) | bits-ui | Svelte | 69.1 | Both have a grid cell that can show content, be disabled and be selected. | This one is a grid and RangeCalendarCell is a grid cell. Only this one has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. Only RangeCalendarCell has room for content in a grid cell and room for content. |
| [CalendarGrid](../rhodist-pilot-bits-ui/bits-ui-calendargrid.md) | bits-ui | Svelte | 64.5 | Both are grids. Both can be disabled, appear only sometimes and show content, and have a grid. | Only this one has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. Only CalendarGrid has a grid that can show content, be disabled and take focus. |
| [RefOptionList](../react-component-select/rc-component-select-refoptionlist.md) | @rc-component/select | React | 66.7 | Both can be selected, react to hover, be disabled and carry a label. | This one is a grid and RefOptionList is a list box. Only RefOptionList has a list box that can be pressed and show content, and has a group that can carry a label. |
