---
name: TableColumnHeader
repository: rhodist-pilot/spark-web
source: packages/components/src/table/internal/TableColumnHeader.tsx
framework: React
written or installed: written
owner: none
score: 65.12
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small dependency tree
  - state coverage
  - style overrides
  - test existence
  - tree shakability
  - usage examples
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TableColumnHeader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TableColumnHeader
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["TableColumnHeader"]{1.0000, 1.0000, 0.7500, 0.1905, 0.0000, 0.1667, 0.7917, 0.8819, 1.0000, 0.5000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 220.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 29.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: column, state, resizeState, stickyHeader, resizeCallbacks. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 20 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `TableColumnHeader.tsx:52`: The `th` element has an implicit role of `columnheader`. Defining this explicitly is redundant and should be avoided.
  - `TableColumnHeader.tsx:84`: The `th` element has an implicit role of `columnheader`. Defining this explicitly is redundant and should be avoided.

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Icon"] --> c["TableColumnHeader"]
  p1["TableColumnResizer"] --> c
  p2["TableHeaderSelectionCheckbox"] --> c
  c --> u0["TableHeaderRowRenderer"]
```

**Components built on TableColumnHeader**

- [TableHeaderRowRenderer](spark-ui-components-tableheaderrowrenderer.md)

## Similarity

```mermaid
quadrantChart
    title TableColumnHeader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TableColumnHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    TableHeaderRowRenderer: [0.70, 0.31]
    TableRoot: [0.37, 0.51]
    Table.Grid: [0.37, 0.51]
    NzThAddOn: [0.32, 0.43]
    NzSelectTopControl: [0.30, 0.54]
    Component: [0.29, 0.55]
    TableColumnResizer: [0.29, 0.51]
    Mentions: [0.28, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TableHeaderRowRenderer](spark-ui-components-tableheaderrowrenderer.md) | @spark-ui/components | React | 53.5 | Both have a column header that can respond to keys, have a button that can respond to keys, and have a text field that can be disabled and change a value. | This one is a column header and TableHeaderRowRenderer is a row. Only TableHeaderRowRenderer has a column header in a row. |
| [TableRoot](spark-ui-components-tableroot.md) | @spark-ui/components | React | 65.5 | Both have a column header that can respond to keys, have a button that can respond to keys, and have a text field that can be disabled and change a value. | This one is a column header and TableRoot is a table. Only TableRoot has a row that can take focus and be pressed, and has a cell that can span rows or columns. |
| [Table.Grid](spark-ui-components-table-grid.md) | @spark-ui/components | React | 65.8 | Both have a column header that can respond to keys, have a button that can respond to keys, and have a text field that can be disabled and change a value. | Only this one has a column header. Only Table.Grid has a row that can take focus and be pressed, and has a cell that can span rows or columns. Not found in Table.Grid: what it is for. |
| [NzThAddOn](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzthaddon.md) | ng-zorro-antd | Angular | 61.0 | Both are column headers. Both can hold a value, change a value and be disabled, and have text that can show content. | Only this one has a column header that can respond to keys, has a button that can respond to keys, and has a text field that can be disabled. Only NzThAddOn has a column header that can be pressed, and has text that can change a value and hold a value. |
| [NzSelectTopControl](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzselecttopcontrol.md) | ng-zorro-antd | Angular | 67.6 | Both can respond to keys, and have a text field that can be disabled, change a value and hold a value. | Only this one has text that can be hidden, and has a button in a column header and a text field in a column header. Only NzSelectTopControl has a text field that can suggest entries and take focus when shown, and has text that can be pressed. Not found in NzSelectTopControl: what it is for. |
| [Component](../ankurk91-vue-flatpickr-component/vue-flatpickr-component-component.md) | vue-flatpickr-component | Vue | 67.9 | Both have a text field that can be disabled, change a value and hold a value. | This one is a column header and Component is a text field. Only this one has a column header that can respond to keys, has a button that can respond to keys, and has text that can be hidden. |
| [TableColumnResizer](spark-ui-components-tablecolumnresizer.md) | @spark-ui/components | React | 65.6 | Both have a text field that can be disabled, change a value and hold a value. | This one is a column header and TableColumnResizer is a text field. Only this one has a column header that can respond to keys, has a button that can respond to keys, and has text that can be hidden. |
| [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) | @rc-component/mentions | React | 71.4 | Both have a text field that can be disabled, change a value and hold a value, and have text that can show content. | Only this one has a column header that can respond to keys, has a button that can respond to keys, and has text that can be hidden. Only Mentions has a text field that can show content, and has a button that can take focus and carry a label. Not found in Mentions: what it is for. |
