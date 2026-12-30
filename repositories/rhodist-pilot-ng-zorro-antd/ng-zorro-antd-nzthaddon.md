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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzColumnKey, nzFilterMultiple, nzSortOrder, nzSortPriority, nzSortDirections, nzFilters, nzSortFn, nzFilterFn, nzShowSort, nzShowFilter, nzCustomFilter, onNzCheckedChange, onNzSortOrderChange, onNzFilterChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 270.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 39.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 23 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### API Design

- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzFilterMultiple, nzShowSort, nzShowFilter, nzCustomFilter. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
| [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) | ng-zorro-antd | Angular | 71.2 | Both have text that can change a value and hold a value, and have a button that can show content and be pressed. | Only this one can react to hover, has a button that can be disabled, and has room for content in a column header. Only NzCheckListContent has a heading, a button and text. Not found in NzCheckListContent: what it is for. |
| [NzTableSelection](ng-zorro-antd-nztableselection.md) | ng-zorro-antd | Angular | 68.3 | Both can react to hover, have text that can change a value and hold a value, and have a list item that can be pressed. | Only this one has a column header that can be pressed, and has a button that can be disabled and be pressed. Only NzTableSelection has text that can carry a label. Not found in NzTableSelection: what it is for. |
| [DateRangePopup](ng-zorro-antd-daterangepopup.md) | ng-zorro-antd | Angular | 74.3 | Both can react to hover, have a list item that can be pressed, and have a button that can be disabled and show content. | This one is a column header and DateRangePopup is a list item. Only this one has text that can change a value and hold a value. Only DateRangePopup can take focus, has a button that can carry a label, and has a list. |
| [TableColumnHeader](../rhodist-pilot-spark-web/spark-ui-components-tablecolumnheader.md) | @spark-ui/components | React | 65.1 | Both are column headers. Both can hold a value, change a value and be disabled, and have text that can show content. | Only this one has a column header that can be pressed, and has text that can change a value and hold a value. Only TableColumnHeader has a column header that can respond to keys, has a button that can respond to keys, and has a text field that can be disabled. |
| [CalendarHeadCell](../rhodist-pilot-bits-ui/bits-ui-calendarheadcell.md) | bits-ui | Svelte | 60.2 | Both are column headers. Both can appear only sometimes, have a column header that can show content, and have room for content in a column header. | Only this one has a column header that can be pressed, and has text that can change a value and hold a value. Only CalendarHeadCell has room for content. |
