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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 220616 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 29283 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: column, state, resizeState, stickyHeader, resizeCallbacks. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 20. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `TableColumnHeader.tsx:52`: The `th` element has an implicit role of `columnheader`. Defining this explicitly is redundant and should be avoided.
  - `TableColumnHeader.tsx:84`: The `th` element has an implicit role of `columnheader`. Defining this explicitly is redundant and should be avoided.

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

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
