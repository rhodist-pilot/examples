---
name: NzTableFilter
repository: rhodist-pilot/ng-zorro-antd
source: components/table/src/addon/filter.component.ts
framework: Angular
written or installed: written
owner: none
score: 69.15
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - loading state handling
  - pluralization
  - state coverage
  - test existence
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzTableFilter

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTableFilter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTableFilter"]{1.0000, 1.0000, 0.8889, 0.0000, 0.0000, 0.5952, 0.9167, 1.0000, 0.8000, 0.4000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: contentTemplate, customFilter, extraTemplate, filterMultiple, listOfFilter, onFilterChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 253.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 37.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: customFilter, filterMultiple. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 9 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-dropdown-menu"] --> c["NzTableFilter"]
  p1["nz-filter-trigger"] --> c
  c --> u0["NzThAddOn"]
```

**Components built on NzTableFilter**

- [NzThAddOn](ng-zorro-antd-nzthaddon.md)

## Similarity

```mermaid
quadrantChart
    title NzTableFilter
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTableFilter: [0.93, 0.50] radius: 8, color: #1a7f37
    NzThAddOn: [0.54, 0.36]
    NzTableSelection: [0.45, 0.49]
    NzCheckList: [0.42, 0.52]
    NzCheckListContent: [0.42, 0.53]
    NzThSelection: [0.41, 0.36]
    DateRangePopup: [0.33, 0.59]
    InnerPopup: [0.32, 0.47]
    CalendarFooter: [0.29, 0.72]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzThAddOn](ng-zorro-antd-nzthaddon.md) | ng-zorro-antd | Angular | 61.0 | Both have text that can change a value and hold a value, have a list item that can be pressed, and have a button that can be disabled. | Only this one has text. Only NzThAddOn has a column header that can be pressed, and has room for content in a column header and text in a column header. Not found in this one: what it is for. |
| [NzTableSelection](ng-zorro-antd-nztableselection.md) | ng-zorro-antd | Angular | 68.3 | Both can react to hover, have text that can change a value and hold a value, and have a list item that can be pressed. | Only this one has a button that can be disabled and be pressed, and has text in a list item. Only NzTableSelection has text that can carry a label. Not found in either: what it is for. |
| [NzCheckList](ng-zorro-antd-nzchecklist.md) | ng-zorro-antd | Angular | 70.2 | Both have text that can change a value and hold a value, and have a button that can show content and be pressed. | Only this one can react to hover, has a button that can be disabled, and has text in a list item. Only NzCheckList has an icon that can draw a picture. Not found in either: what it is for. |
| [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) | ng-zorro-antd | Angular | 71.2 | Both have text that can change a value and hold a value, and have a button that can show content and be pressed. | Only this one can react to hover, has a button that can be disabled, and has text in a list item. Only NzCheckListContent has an icon that can draw a picture. Not found in either: what it is for. |
| [NzThSelection](ng-zorro-antd-nzthselection.md) | ng-zorro-antd | Angular | 60.9 | Both can react to hover, have text that can change a value and hold a value, and have a list item that can be pressed. | Only this one has a button that can be disabled and be pressed, and has text in a list item. Only NzThSelection has text that can carry a label, and has room for content in a column header and text in a column header. Not found in this one: what it is for. |
| [DateRangePopup](ng-zorro-antd-daterangepopup.md) | ng-zorro-antd | Angular | 74.3 | Both can react to hover, have a list item that can be pressed, and have a button that can be disabled and show content. | Only this one has text that can change a value and hold a value. Only DateRangePopup can take focus, and has a button that can carry a label. Not found in this one: what it is for. |
| [InnerPopup](ng-zorro-antd-innerpopup.md) | ng-zorro-antd | Angular | 67.3 | Both can react to hover, have a list item that can be pressed, and have a button that can show content and be pressed. | Only this one has text that can change a value and hold a value, and has a button that can be disabled. Not found in either: what it is for. |
| [CalendarFooter](ng-zorro-antd-calendarfooter.md) | ng-zorro-antd | Angular | 82.2 | Both have a button that can be disabled, show content and be pressed, and have a list item in a list. | Only this one can react to hover, and has text that can change a value and hold a value. Only CalendarFooter has a button that can carry a label. Not found in either: what it is for. |
