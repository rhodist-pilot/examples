---
name: TableBodyCellRenderer
repository: rhodist-pilot/spark-web
source: packages/components/src/table/internal/TableBodyCellRenderer.tsx
framework: React
written or installed: written
owner: none
score: 63.12
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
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
rhodist version: source-42e1f44fabbe
---

# TableBodyCellRenderer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TableBodyCellRenderer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TableBodyCellRenderer"]{1.0000, 0.7500, 0.1429, 0.0000, 0.1667, 0.9625, 0.8819, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: cell, state, resizeState. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 194005 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 25031 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["TableSelectionCheckbox"] --> c["TableBodyCellRenderer"]
  c --> u0["TableBodyRowRenderer"]
```

**Components built on TableBodyCellRenderer**

- [TableBodyRowRenderer](spark-ui-components-tablebodyrowrenderer.md)

## Similarity

```mermaid
quadrantChart
    title TableBodyCellRenderer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TableBodyCellRenderer: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTableFixedRow: [0.42, 0.61]
    TableCell: [0.38, 0.37]
    Td · docs: [0.38, 0.37]
    Td · naive-ui: [0.38, 0.66]
    TableBodyRowRenderer: [0.38, 0.32]
    NzTdAddOn: [0.37, 0.58]
    Accordion: [0.30, 0.65]
    Calendar: [0.30, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTableFixedRow](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztablefixedrow.md) | ng-zorro-antd | Angular | 70.0 | Both are cells. Both can appear only sometimes, and have a cell that can show content. | Only this one has a cell that can respond to keys, has text that can show content, and has text in a cell. Only NzTableFixedRow has room for content in a cell. |
| [TableCell](../rhodist-pilot-bits-ui/docs-tablecell.md) | docs | Svelte | 55.4 | Both are cells. Both have a cell that can show content. | Only this one has a cell that can respond to keys, has text that can show content, and has text in a cell. Only TableCell has room for content in a cell. |
| [Td · docs](../rhodist-pilot-bits-ui/docs-td.md) | docs | Svelte | 55.4 | Both are cells. Both have a cell that can show content. | Only this one has a cell that can respond to keys, has text that can show content, and has text in a cell. Only Td · docs has room for content in a cell. |
| [Td · naive-ui](../rhodist-pilot-naive-ui/naive-ui-td.md) | naive-ui | Vue | 72.4 | Both are cells. Both have a cell that can show content. | Only this one has a cell that can respond to keys, has text that can show content, and has text in a cell. Only Td · naive-ui has room for content in a cell. |
| [TableBodyRowRenderer](spark-ui-components-tablebodyrowrenderer.md) | @spark-ui/components | React | 52.3 | Both have a cell that can respond to keys and show content, have text that can show content, and have text in a cell. | This one is a cell and TableBodyRowRenderer is a row. Only TableBodyRowRenderer has a row that can take focus and be pressed, and has a cell in a row. |
| [NzTdAddOn](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztdaddon.md) | ng-zorro-antd | Angular | 68.0 | Both are cells. Both have a cell that can show content, have text that can show content, and have text in a cell. | Only this one has a cell that can respond to keys. Only NzTdAddOn has text that can change a value, hold a value and carry a label. |
| [Accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordion.md) | @radix-ui/react-accordion | React | 72.0 | Both can respond to keys, appear only sometimes and show content. | Only this one has text in a cell and room for content in text. Not found in Accordion: what it is for. |
| [Calendar](../rhodist-pilot-bits-ui/bits-ui-calendar.md) | bits-ui | Svelte | 69.0 | Both can respond to keys, appear only sometimes and show content. | Only this one has text in a cell. Only Calendar has room for content. Not found in Calendar: what it is for. |
