---
name: TableBodyRowRenderer
repository: rhodist-pilot/spark-web
source: packages/components/src/table/internal/TableBodyRowRenderer.tsx
framework: React
written or installed: written
owner: none
score: 52.31
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - input documentation
  - labels from page
  - pluralization
  - small dependency tree
  - state coverage
  - style overrides
  - test existence
  - tree shakability
  - usage examples
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TableBodyRowRenderer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TableBodyRowRenderer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["TableBodyRowRenderer"]{0.5000, 1.0000, 0.7500, 0.1429, 0.0000, 0.1667, 1.0000, 0.8819, 0.0000, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: item, state, resizeState. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 234423 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 31689 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["TableBodyCellRenderer"] --> c["TableBodyRowRenderer"]
  c --> u0["TableRoot"]
```

**Components built on TableBodyRowRenderer**

- [TableRoot](spark-ui-components-tableroot.md)

## Similarity

```mermaid
quadrantChart
    title TableBodyRowRenderer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TableBodyRowRenderer: [0.93, 0.50] radius: 8, color: #1a7f37
    TableBodyCellRenderer: [0.38, 0.68]
    TableRoot: [0.30, 0.72]
    Table.Grid: [0.30, 0.72]
    Row: [0.26, 0.83]
    CollapsePanel: [0.25, 0.81]
    TableHeaderRowRenderer: [0.25, 0.52]
    NzTrMeasure: [0.24, 0.72]
    ColorPickerSwatches: [0.23, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TableBodyCellRenderer](spark-ui-components-tablebodycellrenderer.md) | @spark-ui/components | React | 63.1 | Both have a cell that can respond to keys and show content, have text that can show content, and have text in a cell. | This one is a row and TableBodyCellRenderer is a cell. Only this one has a row that can take focus and be pressed, and has a cell in a row. |
| [TableRoot](spark-ui-components-tableroot.md) | @spark-ui/components | React | 65.5 | Both have a row that can take focus and be pressed, and have a cell that can respond to keys and show content. | This one is a row and TableRoot is a table. Only TableRoot has a cell that can span rows or columns, has a column header that can respond to keys, and has a button that can respond to keys. |
| [Table.Grid](spark-ui-components-table-grid.md) | @spark-ui/components | React | 65.8 | Both have a row that can take focus and be pressed, and have a cell that can respond to keys and show content. | Only this one has a row. Only Table.Grid has a cell that can span rows or columns, has a column header that can respond to keys, and has a button that can respond to keys. Not found in Table.Grid: what it is for. |
| [Row](../rhodist-pilot-ant-design/antd-components-descriptions-row-row.md) | antd | React | 72.4 | Both are rows. Both can appear only sometimes, have text that can show content, and have a row. | Only this one has a row that can take focus and be pressed, and has a cell that can respond to keys. Only Row has text in a row. |
| [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) | @rc-component/collapse | React | 70.7 | Both can respond to keys, take focus and be pressed, and have text that can show content. | Only CollapsePanel has text that can respond to keys, take focus and be pressed. Not found in CollapsePanel: what it is for. |
| [TableHeaderRowRenderer](spark-ui-components-tableheaderrowrenderer.md) | @spark-ui/components | React | 53.5 | Both are rows. Both can respond to keys and appear only sometimes, have text that can show content, and have a row. | Only this one has a row that can take focus and be pressed, and has a cell that can respond to keys. Only TableHeaderRowRenderer has a column header that can respond to keys, has a button that can respond to keys, and has a text field that can be disabled. |
| [NzTrMeasure](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztrmeasure.md) | ng-zorro-antd | Angular | 65.6 | Both are rows. Both have a cell in a row and a row. | Only this one has a row that can take focus and be pressed, and has a cell that can respond to keys. |
| [ColorPickerSwatches](../rhodist-pilot-naive-ui/naive-ui-colorpickerswatches.md) | naive-ui | Vue | 58.7 | Both can respond to keys, take focus, be pressed and appear only sometimes. | Only this one has a cell that can show content, has text that can show content, and has text in a cell. Not found in ColorPickerSwatches: what it is for. |
