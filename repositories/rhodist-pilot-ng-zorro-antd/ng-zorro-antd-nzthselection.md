---
name: NzThSelection
repository: rhodist-pilot/ng-zorro-antd
source: components/table/src/cell/th-selection.component.ts
framework: Angular
written or installed: written
owner: none
score: 60.85
findings:
  - changelog
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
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
rhodist version: source-104857db1256
---

# NzThSelection

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzThSelection
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzThSelection"]{1.0000, 0.7917, 0.0000, 0.0000, 0.5952, 0.9167, 1.0000, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzSelections, nzChecked, nzDisabled, nzIndeterminate, nzLabel, nzShowCheckbox, nzShowRowSelection, onNzCheckedChange. Say what each one controls, which values it accepts and its default. _Effort: small._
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

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 147.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 21.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: nzChecked, nzDisabled, nzIndeterminate, nzShowCheckbox, nzShowRowSelection. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-table-selection"] --> c["NzThSelection"]
```

## Similarity

```mermaid
quadrantChart
    title NzThSelection
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzThSelection: [0.93, 0.50] radius: 8, color: #1a7f37
    NzThAddOn: [0.60, 0.50]
    NzTableSelection: [0.59, 0.62]
    NzTableFilter: [0.41, 0.64]
    NzTdAddOn: [0.32, 0.62]
    NzCheckList: [0.32, 0.66]
    NzCheckListContent: [0.32, 0.67]
    CalendarHeadCell: [0.30, 0.49]
    TableHead: [0.29, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzThAddOn](ng-zorro-antd-nzthaddon.md) | ng-zorro-antd | Angular | 61.0 | Both are column headers. Both have text that can change a value and hold a value, have a column header that can show content, and have a list item that can be pressed. | Only this one has text that can carry a label. Only NzThAddOn has a column header that can be pressed, and has a button that can be disabled and be pressed. |
| [NzTableSelection](ng-zorro-antd-nztableselection.md) | ng-zorro-antd | Angular | 68.3 | Both have text that can change a value and hold a value, and have a list item that can be pressed and show content. | Only this one has room for content in a column header and text in a column header. Only NzTableSelection has text. Not found in NzTableSelection: what it is for. |
| [NzTableFilter](ng-zorro-antd-nztablefilter.md) | ng-zorro-antd | Angular | 69.2 | Both can react to hover, have text that can change a value and hold a value, and have a list item that can be pressed. | Only this one has text that can carry a label, and has room for content in a column header and text in a column header. Only NzTableFilter has a button that can be disabled and be pressed, and has text in a list item. Not found in NzTableFilter: what it is for. |
| [NzTdAddOn](ng-zorro-antd-nztdaddon.md) | ng-zorro-antd | Angular | 68.0 | Both can appear only sometimes, and have text that can change a value, hold a value and carry a label. | This one is a column header and NzTdAddOn is a cell. Only this one has a column header that can show content, and has a list item that can be pressed and show content. Only NzTdAddOn has a button in a cell, room for content in a cell and text in a cell. |
| [NzCheckList](ng-zorro-antd-nzchecklist.md) | ng-zorro-antd | Angular | 70.2 | Both can be pressed and appear only sometimes, and have text that can change a value and hold a value. | Only this one can react to hover, has text that can carry a label, and has room for content in a column header. Only NzCheckList has a button that can be pressed, and has a heading. Not found in NzCheckList: what it is for. |
| [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) | ng-zorro-antd | Angular | 71.0 | Both can be pressed and appear only sometimes, and have text that can change a value and hold a value. | Only this one can react to hover, has text that can carry a label, and has room for content in a column header. Only NzCheckListContent has a button that can be pressed, and has a heading. Not found in NzCheckListContent: what it is for. |
| [CalendarHeadCell](../rhodist-pilot-bits-ui/bits-ui-calendarheadcell.md) | bits-ui | Svelte | 60.2 | Both are column headers. Both can appear only sometimes, have a column header that can show content, and have room for content in a column header. | Only this one has text that can change a value and hold a value, and has a list item that can be pressed. Only CalendarHeadCell has room for content. |
| [TableHead](../rhodist-pilot-bits-ui/docs-tablehead.md) | docs | Svelte | 55.4 | Both are column headers. Both have a column header that can show content, and have room for content in a column header. | Only this one has text that can change a value and hold a value, and has a list item that can be pressed. |
