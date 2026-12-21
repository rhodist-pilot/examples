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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: contentTemplate, customFilter, extraTemplate, filterMultiple, listOfFilter, onFilterChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 253224 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 37374 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: customFilter, filterMultiple. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 9 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
| [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) | ng-zorro-antd | Angular | 71.0 | Both have text that can change a value and hold a value, and have a button that can show content and be pressed. | Only this one can react to hover, has a button that can be disabled, and has text in a list item. Only NzCheckListContent has an icon that can draw a picture. Not found in either: what it is for. |
| [NzThSelection](ng-zorro-antd-nzthselection.md) | ng-zorro-antd | Angular | 60.9 | Both can react to hover, have text that can change a value and hold a value, and have a list item that can be pressed. | Only this one has a button that can be disabled and be pressed, and has text in a list item. Only NzThSelection has text that can carry a label, and has room for content in a column header and text in a column header. Not found in this one: what it is for. |
| [DateRangePopup](ng-zorro-antd-daterangepopup.md) | ng-zorro-antd | Angular | 74.3 | Both can react to hover, have a list item that can be pressed, and have a button that can be disabled and show content. | Only this one has text that can change a value and hold a value. Only DateRangePopup can take focus, and has a button that can carry a label. Not found in this one: what it is for. |
| [InnerPopup](ng-zorro-antd-innerpopup.md) | ng-zorro-antd | Angular | 67.3 | Both can react to hover, have a list item that can be pressed, and have a button that can show content and be pressed. | Only this one has text that can change a value and hold a value, and has a button that can be disabled. Not found in either: what it is for. |
| [CalendarFooter](ng-zorro-antd-calendarfooter.md) | ng-zorro-antd | Angular | 82.2 | Both have a button that can be disabled, show content and be pressed, and have a list item in a list. | Only this one can react to hover, and has text that can change a value and hold a value. Only CalendarFooter has a button that can carry a label. Not found in either: what it is for. |
