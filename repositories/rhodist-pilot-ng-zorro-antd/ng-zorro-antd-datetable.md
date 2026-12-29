---
name: DateTable
repository: rhodist-pilot/ng-zorro-antd
source: components/date-picker/lib/date-table.component.ts
framework: Angular
written or installed: written
owner: none
score: 67.15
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
  - input defaults
  - input documentation
  - interaction tests
  - labels from page
  - null tolerance
  - pluralization
  - simple functions
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - DecadeTable
  - MonthTable
  - QuarterTable
  - YearTable
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# DateTable

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DateTable
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["DateTable"]{0.8333, 1.0000, 0.8000, 0.0000, 0.3077, 0.5952, 0.8792, 1.0000, 0.8000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: format. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 86.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 13.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title DateTable
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DateTable: [0.93, 0.50] radius: 8, color: #1a7f37
    DecadeTable: [0.91, 0.54]
    MonthTable: [0.91, 0.53]
    QuarterTable: [0.91, 0.53]
    YearTable: [0.91, 0.53]
    CalendarCell: [0.26, 0.53]
    RangeCalendarCell: [0.26, 0.53]
    CalendarGrid: [0.21, 0.46]
    RefOptionList: [0.20, 0.49]
```

The most similar is DecadeTable. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DecadeTable](ng-zorro-antd-decadetable.md) | ng-zorro-antd | Angular | 69.5 | Both are grids. Both have a grid cell that can react to hover, carry a label and be pressed, and have a column header that can carry a label. | — |
| [MonthTable](ng-zorro-antd-monthtable.md) | ng-zorro-antd | Angular | 69.2 | Both are grids. Both have a grid cell that can react to hover, carry a label and be pressed, and have a column header that can carry a label. | — |
| [QuarterTable](ng-zorro-antd-quartertable.md) | ng-zorro-antd | Angular | 69.2 | Both are grids. Both have a grid cell that can react to hover, carry a label and be pressed, and have a column header that can carry a label. | — |
| [YearTable](ng-zorro-antd-yeartable.md) | ng-zorro-antd | Angular | 69.2 | Both are grids. Both have a grid cell that can react to hover, carry a label and be pressed, and have a column header that can carry a label. | — |
| [CalendarCell](../rhodist-pilot-bits-ui/bits-ui-calendarcell.md) | bits-ui | Svelte | 69.1 | Both have a grid cell that can show content, be disabled and be selected. | This one is a grid and CalendarCell is a grid cell. Only this one has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. Only CalendarCell has room for content in a grid cell and room for content. |
| [RangeCalendarCell](../rhodist-pilot-bits-ui/bits-ui-rangecalendarcell.md) | bits-ui | Svelte | 69.1 | Both have a grid cell that can show content, be disabled and be selected. | This one is a grid and RangeCalendarCell is a grid cell. Only this one has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. Only RangeCalendarCell has room for content in a grid cell and room for content. |
| [CalendarGrid](../rhodist-pilot-bits-ui/bits-ui-calendargrid.md) | bits-ui | Svelte | 64.5 | Both are grids. Both can be disabled, appear only sometimes and show content, and have a grid. | Only this one has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. Only CalendarGrid has a grid that can show content, be disabled and take focus. |
| [RefOptionList](../react-component-select/rc-component-select-refoptionlist.md) | @rc-component/select | React | 66.7 | Both can be selected, react to hover, be disabled and carry a label. | This one is a grid and RefOptionList is a list box. Only RefOptionList has a list box that can be pressed and show content, and has a group that can carry a label. |
