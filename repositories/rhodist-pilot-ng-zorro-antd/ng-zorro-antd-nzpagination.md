---
name: NzPagination
repository: rhodist-pilot/ng-zorro-antd
source: components/pagination/pagination.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 65.61
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - pluralization
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - NzPaginationSimple
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzPagination

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzPagination
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzPagination"]{1.0000, 0.7006, 0.0000, 0.5692, 0.5952, 0.9167, 1.0000, 0.0000, 0.3750, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onNzPageSizeChange, onNzPageIndexChange, nzShowTotal, nzItemRender, nzSize, nzPageSizeOptions, nzShowSizeChanger, nzShowQuickJumper, nzSimple, nzDisabled, nzResponsive, nzHideOnSinglePage, nzTotal, nzPageIndex, nzPageSize, nzAlign. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 286236 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 42218 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 16 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: nzShowSizeChanger, nzShowQuickJumper, nzSimple, nzDisabled, nzResponsive, nzHideOnSinglePage, nzTotal, nzPageIndex, nzPageSize. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-pagination-default"] --> c["NzPagination"]
  p1["nz-pagination-simple"] --> c
  c --> u0["NzTable"]
```

**Components built on NzPagination**

- [NzTable](ng-zorro-antd-nztable.md)

## Similarity

```mermaid
quadrantChart
    title NzPagination
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzPagination: [0.93, 0.50] radius: 8, color: #1a7f37
    NzPaginationSimple: [0.75, 0.60]
    NzTable: [0.57, 0.47]
    NzPaginationItem: [0.29, 0.70]
    NzCronExpression: [0.28, 0.54]
    NzTimePicker: [0.26, 0.59]
    NzPaginationDefault: [0.26, 0.52]
    NzTransferList: [0.23, 0.60]
    MenuItem: [0.22, 0.71]
```

The most similar is NzPaginationSimple. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) | ng-zorro-antd | Angular | 71.6 | Both have a list item that can be disabled, carry a label and be pressed, and have a text field that can respond to keys. | Not found in this one: what it is for. |
| [NzTable](ng-zorro-antd-nztable.md) | ng-zorro-antd | Angular | 63.5 | Both have a list item that can be disabled, carry a label and be pressed, and have a text field that can respond to keys. | Only NzTable can scroll, has a row group that can show content, and has a row group in a table. Not found in either: what it is for. |
| [NzPaginationItem](ng-zorro-antd-nzpaginationitem.md) | ng-zorro-antd | Angular | 77.8 | Both can be disabled, and have a list item that can carry a label, be pressed and show content. | Only this one has a list item that can be disabled, and has a text field that can respond to keys and be disabled. Only NzPaginationItem has a button that can carry a label and be disabled, and has a button in a list item. Not found in this one: what it is for. |
| [NzCronExpression](ng-zorro-antd-nzcronexpression.md) | ng-zorro-antd | Angular | 68.2 | Both can be pressed, have a list item that can show content, and have a text field that can be disabled and hold a value. | Only this one has a list item that can be disabled and carry a label, and has a text field that can respond to keys. Only NzCronExpression has a text field that can work in a form, react to focus and change a value. Not found in either: what it is for. |
| [NzTimePicker](ng-zorro-antd-nztimepicker.md) | ng-zorro-antd | Angular | 71.1 | Both have a list item that can be pressed, and have a text field that can respond to keys, be disabled and hold a value. | Only this one has a list item that can be disabled and carry a label. Only NzTimePicker has a text field that can suggest entries, react to focus and be read-only. Not found in this one: what it is for. |
| [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) | ng-zorro-antd | Angular | 67.0 | Both can appear only sometimes, have a list item that can be disabled and show content, and have a list item in a list. | Only this one has a list item that can carry a label and be pressed, and has a text field that can respond to keys. Not found in this one: what it is for. |
| [NzTransferList](ng-zorro-antd-nztransferlist.md) | ng-zorro-antd | Angular | 71.4 | Both have a list item that can be pressed and show content, and have a text field that can be disabled and hold a value. | Only this one has a list item that can be disabled and carry a label, and has a text field that can respond to keys. Only NzTransferList has a text field that can show a hint and change a value, and has a button that can take focus. Not found in this one: what it is for. |
| [MenuItem](../react-component-menu/rc-component-menu-menuitem.md) | @rc-component/menu | React | 78.0 | Both can respond to keys, and have a list item that can be disabled, be pressed and show content. | Only this one has a list item that can carry a label, and has a text field that can respond to keys and be disabled. Only MenuItem has a list item that can react to focus, respond to keys and take focus. Not found in this one: what it is for. |
