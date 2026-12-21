---
name: NzThAddOn
repository: rhodist-pilot/ng-zorro-antd
source: components/table/src/cell/th-addon.component.ts
framework: Angular
written or installed: written
owner: none
score: 61.05
findings:
  - changelog
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - loading state handling
  - null tolerance
  - pluralization
  - simple functions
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

# NzThAddOn

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzThAddOn
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzThAddOn"]{0.7500, 1.0000, 0.8078, 0.0000, 0.0000, 0.5952, 0.7542, 1.0000, 0.0000, 0.3428, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzColumnKey, nzFilterMultiple, nzSortOrder, nzSortPriority, nzSortDirections, nzFilters, nzSortFn, nzFilterFn, nzShowSort, nzShowFilter, nzCustomFilter, onNzCheckedChange, onNzSortOrderChange, onNzFilterChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 270670 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 39688 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 23. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### API Design

- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: nzFilterMultiple, nzShowSort, nzShowFilter, nzCustomFilter. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-table-filter"] --> c["NzThAddOn"]
  p1["nz-table-sorters"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzThAddOn
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzThAddOn: [0.93, 0.50] radius: 8, color: #1a7f37
    NzThSelection: [0.60, 0.50]
    NzTableFilter: [0.54, 0.64]
    NzCheckList: [0.39, 0.65]
    NzCheckListContent: [0.39, 0.67]
    NzTableSelection: [0.36, 0.62]
    DateRangePopup: [0.32, 0.72]
    TableColumnHeader: [0.32, 0.57]
    CalendarHeadCell: [0.27, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzThSelection](ng-zorro-antd-nzthselection.md) | ng-zorro-antd | Angular | 60.9 | Both are column headers. Both have text that can change a value and hold a value, have a column header that can show content, and have a list item that can be pressed. | Only this one has a column header that can be pressed, and has a button that can be disabled and be pressed. Only NzThSelection has text that can carry a label. |
| [NzTableFilter](ng-zorro-antd-nztablefilter.md) | ng-zorro-antd | Angular | 69.2 | Both have text that can change a value and hold a value, have a list item that can be pressed, and have a button that can be disabled. | Only this one has a column header that can be pressed, and has room for content in a column header and text in a column header. Only NzTableFilter has text. Not found in NzTableFilter: what it is for. |
| [NzCheckList](ng-zorro-antd-nzchecklist.md) | ng-zorro-antd | Angular | 70.2 | Both have text that can change a value and hold a value, and have a button that can show content and be pressed. | Only this one can react to hover, has a button that can be disabled, and has room for content in a column header. Only NzCheckList has a heading, a button and text. Not found in NzCheckList: what it is for. |
| [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) | ng-zorro-antd | Angular | 71.0 | Both have text that can change a value and hold a value, and have a button that can show content and be pressed. | Only this one can react to hover, has a button that can be disabled, and has room for content in a column header. Only NzCheckListContent has a heading, a button and text. Not found in NzCheckListContent: what it is for. |
| [NzTableSelection](ng-zorro-antd-nztableselection.md) | ng-zorro-antd | Angular | 68.3 | Both can react to hover, have text that can change a value and hold a value, and have a list item that can be pressed. | Only this one has a column header that can be pressed, and has a button that can be disabled and be pressed. Only NzTableSelection has text that can carry a label. Not found in NzTableSelection: what it is for. |
| [DateRangePopup](ng-zorro-antd-daterangepopup.md) | ng-zorro-antd | Angular | 74.3 | Both can react to hover, have a list item that can be pressed, and have a button that can be disabled and show content. | This one is a column header and DateRangePopup is a list item. Only this one has text that can change a value and hold a value. Only DateRangePopup can take focus, has a button that can carry a label, and has a list. |
| [TableColumnHeader](../rhodist-pilot-spark-web/spark-ui-components-tablecolumnheader.md) | @spark-ui/components | React | 65.1 | Both are column headers. Both can hold a value, change a value and be disabled, and have text that can show content. | Only this one has a column header that can be pressed, and has text that can change a value and hold a value. Only TableColumnHeader has a column header that can respond to keys, has a button that can respond to keys, and has a text field that can be disabled. |
| [CalendarHeadCell](../rhodist-pilot-bits-ui/bits-ui-calendarheadcell.md) | bits-ui | Svelte | 60.2 | Both are column headers. Both can appear only sometimes, have a column header that can show content, and have room for content in a column header. | Only this one has a column header that can be pressed, and has text that can change a value and hold a value. Only CalendarHeadCell has room for content. |
