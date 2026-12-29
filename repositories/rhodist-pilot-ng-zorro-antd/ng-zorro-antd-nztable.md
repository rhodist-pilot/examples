---
name: NzTable
repository: rhodist-pilot/ng-zorro-antd
source: components/table/src/table/table.component.ts
framework: Angular
written or installed: written
owner: none
score: 63.54
findings:
  - accessibility tests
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
  - interaction tests
  - loading state handling
  - null tolerance
  - pluralization
  - simple functions
  - small files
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

# NzTable

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTable
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTable"]{1.0000, 0.7462, 0.0000, 0.3077, 0.5952, 0.8731, 1.0000, 0.0000, 0.3795, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzTableLayout, nzShowTotal, nzItemRender, nzTitle, nzFooter, nzNoResult, nzPageSizeOptions, nzVirtualItemSize, nzVirtualMaxBufferPx, nzVirtualMinBufferPx, nzVirtualForTrackBy, nzLoadingDelay, nzPageIndex, nzPageSize, nzTotal, nzWidthConfig, nzData, nzCustomColumn, nzPaginationPosition, nzScroll, noDataVirtualHeight, nzPaginationType, nzFrontPagination, nzTemplateMode, nzShowPagination, nzLoading, nzOuterBordered, nzLoadingIndicator, nzBordered, nzSize, nzShowSizeChanger, nzHideOnSinglePage, nzShowQuickJumper, nzSimple, onNzPageSizeChange, onNzPageIndexChange, onNzQueryParams, onNzCurrentPageDataChange, onNzCustomColumnChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 363.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 51.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 64.4 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 39 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzPageSizeOptions, nzVirtualItemSize, nzVirtualMaxBufferPx, nzVirtualMinBufferPx, nzLoadingDelay, nzPageIndex, nzPageSize, nzTotal, noDataVirtualHeight, nzFrontPagination, nzTemplateMode, nzShowPagination, nzLoading, nzOuterBordered. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 10 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 367 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-pagination"] --> c["NzTable"]
  p1["nz-spin"] --> c
  p2["nz-table-inner-default"] --> c
  p3["nz-table-inner-scroll"] --> c
  p4["nz-table-title-footer"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzTable
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTable: [0.93, 0.50] radius: 8, color: #1a7f37
    NzPagination: [0.57, 0.53]
    NzPaginationSimple: [0.57, 0.63]
    NzTimePicker: [0.25, 0.63]
    NzCronExpression: [0.23, 0.58]
    NzPaginationItem: [0.23, 0.74]
    NzTransferList: [0.22, 0.63]
    ListBody: [0.20, 0.70]
    NzSelectTopControl: [0.20, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzPagination](ng-zorro-antd-nzpagination.md) | ng-zorro-antd | Angular | 65.6 | Both have a list item that can be disabled, carry a label and be pressed, and have a text field that can respond to keys. | Only this one can scroll, has a row group that can show content, and has a row group in a table. Not found in either: what it is for. |
| [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) | ng-zorro-antd | Angular | 71.6 | Both have a list item that can be disabled, carry a label and be pressed, and have a text field that can respond to keys. | Only this one can scroll, has a row group that can show content, and has a row group in a table. Not found in this one: what it is for. |
| [NzTimePicker](ng-zorro-antd-nztimepicker.md) | ng-zorro-antd | Angular | 71.1 | Both have a list item that can be pressed, and have a text field that can respond to keys, be disabled and hold a value. | Only this one can scroll, and has a list item that can be disabled and carry a label. Only NzTimePicker has a text field that can suggest entries, react to focus and be read-only. Not found in this one: what it is for. |
| [NzCronExpression](ng-zorro-antd-nzcronexpression.md) | ng-zorro-antd | Angular | 68.2 | Both can be pressed, have a list item that can show content, and have a text field that can be disabled and hold a value. | Only this one has a list item that can be disabled and carry a label, and has a row group that can show content. Only NzCronExpression has a text field that can work in a form, react to focus and change a value. Not found in either: what it is for. |
| [NzPaginationItem](ng-zorro-antd-nzpaginationitem.md) | ng-zorro-antd | Angular | 77.8 | Both can be disabled, and have a list item that can carry a label, be pressed and show content. | Only this one has a list item that can be disabled, has a row group that can show content, and has a text field that can respond to keys. Only NzPaginationItem has a button that can carry a label and be disabled, and has a button in a list item. Not found in this one: what it is for. |
| [NzTransferList](ng-zorro-antd-nztransferlist.md) | ng-zorro-antd | Angular | 71.4 | Both have a list item that can be pressed and show content, and have a text field that can be disabled and hold a value. | Only this one has a list item that can be disabled and carry a label, and has a row group that can show content. Only NzTransferList has a text field that can show a hint and change a value, and has a button that can take focus. Not found in this one: what it is for. |
| [ListBody](../rhodist-pilot-ant-design/antd-listbody.md) | antd | React | 75.5 | Both can scroll, be disabled and be pressed, and have a list item that can carry a label. | Only this one has a list item that can be disabled and be pressed, and has a text field that can respond to keys. Only ListBody has text that can react to hover and be pressed, and has a button that can carry a label. Not found in this one: what it is for. |
| [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) | ng-zorro-antd | Angular | 67.6 | Both can respond to keys and carry a label, and have a text field that can be disabled and hold a value. | Only this one has a list item that can be disabled and show content, and has a row group that can show content. Only NzSelectTopControl has a text field that can suggest entries, take focus when shown and change a value. Not found in either: what it is for. |
