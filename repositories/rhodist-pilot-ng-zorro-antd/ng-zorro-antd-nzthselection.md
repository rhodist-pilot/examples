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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzSelections, nzChecked, nzDisabled, nzIndeterminate, nzLabel, nzShowCheckbox, nzShowRowSelection, onNzCheckedChange. _Effort: small._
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

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 147512 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 21663 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: nzChecked, nzDisabled, nzIndeterminate, nzShowCheckbox, nzShowRowSelection. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
