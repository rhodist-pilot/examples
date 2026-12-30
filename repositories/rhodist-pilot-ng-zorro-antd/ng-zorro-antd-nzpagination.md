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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onNzPageSizeChange, onNzPageIndexChange, nzShowTotal, nzItemRender, nzSize, nzPageSizeOptions, nzShowSizeChanger, nzShowQuickJumper, nzSimple, nzDisabled, nzResponsive, nzHideOnSinglePage, nzTotal, nzPageIndex, nzPageSize, nzAlign. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 286.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 42.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 16 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzShowSizeChanger, nzShowQuickJumper, nzSimple, nzDisabled, nzResponsive, nzHideOnSinglePage, nzTotal, nzPageIndex, nzPageSize. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
    NzTransferList: [0.23, 0.61]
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
| [NzTransferList](ng-zorro-antd-nztransferlist.md) | ng-zorro-antd | Angular | 72.2 | Both have a list item that can be pressed and show content, and have a text field that can be disabled and hold a value. | Only this one has a list item that can be disabled and carry a label, and has a text field that can respond to keys. Only NzTransferList has a text field that can show a hint and change a value, and has a button that can take focus. Not found in this one: what it is for. |
| [MenuItem](../react-component-menu/rc-component-menu-menuitem.md) | @rc-component/menu | React | 78.0 | Both can respond to keys, and have a list item that can be disabled, be pressed and show content. | Only this one has a list item that can carry a label, and has a text field that can respond to keys and be disabled. Only MenuItem has a list item that can react to focus, respond to keys and take focus. Not found in this one: what it is for. |
