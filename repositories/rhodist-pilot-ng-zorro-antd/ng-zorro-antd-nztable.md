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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzTableLayout, nzShowTotal, nzItemRender, nzTitle, nzFooter, nzNoResult, nzPageSizeOptions, nzVirtualItemSize, nzVirtualMaxBufferPx, nzVirtualMinBufferPx, nzVirtualForTrackBy, nzLoadingDelay, nzPageIndex, nzPageSize, nzTotal, nzWidthConfig, nzData, nzCustomColumn, nzPaginationPosition, nzScroll, noDataVirtualHeight, nzPaginationType, nzFrontPagination, nzTemplateMode, nzShowPagination, nzLoading, nzOuterBordered, nzLoadingIndicator, nzBordered, nzSize, nzShowSizeChanger, nzHideOnSinglePage, nzShowQuickJumper, nzSimple, onNzPageSizeChange, onNzPageIndexChange, onNzQueryParams, onNzCurrentPageDataChange, onNzCustomColumnChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 363253 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 51864 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 64.4 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 39 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: nzPageSizeOptions, nzVirtualItemSize, nzVirtualMaxBufferPx, nzVirtualMinBufferPx, nzLoadingDelay, nzPageIndex, nzPageSize, nzTotal, noDataVirtualHeight, nzFrontPagination, nzTemplateMode, nzShowPagination, nzLoading, nzOuterBordered. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 10 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 367 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
