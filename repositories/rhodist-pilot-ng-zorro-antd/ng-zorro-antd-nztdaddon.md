---
name: NzTdAddOn
repository: rhodist-pilot/ng-zorro-antd
source: components/table/src/cell/td-addon.component.ts
framework: Angular
written or installed: written
owner: none
score: 67.99
findings:
  - button name
  - changelog
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input documentation
  - state coverage
  - test existence
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzTdAddOn

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTdAddOn
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTdAddOn"]{0.7500, 1.0000, 0.7712, 0.0000, 0.0000, 0.5952, 0.9167, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzChecked, nzDisabled, nzIndeterminate, nzLabel, nzIndentSize, nzShowExpand, nzShowCheckbox, nzExpand, nzExpandIcon, onNzCheckedChange, onNzExpandChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 59.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 10.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: nzChecked, nzDisabled, nzIndeterminate, nzIndentSize, nzShowExpand, nzShowCheckbox, nzExpand. Add a type to each one. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzTdAddOn
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTdAddOn: [0.93, 0.50] radius: 8, color: #1a7f37
    TableBodyCellRenderer: [0.37, 0.42]
    NzTableSelection: [0.36, 0.50]
    NzTableFixedRow: [0.34, 0.53]
    TableCell: [0.33, 0.29]
    Td · docs: [0.33, 0.29]
    Td · naive-ui: [0.33, 0.57]
    NzThSelection: [0.32, 0.38]
    NzCheckList: [0.31, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TableBodyCellRenderer](../rhodist-pilot-spark-web/spark-ui-components-tablebodycellrenderer.md) | @spark-ui/components | React | 63.1 | Both are cells. Both have a cell that can show content, have text that can show content, and have text in a cell. | Only this one has text that can change a value, hold a value and carry a label. Only TableBodyCellRenderer has a cell that can respond to keys. |
| [NzTableSelection](ng-zorro-antd-nztableselection.md) | ng-zorro-antd | Angular | 68.3 | Both can appear only sometimes, and have text that can change a value, hold a value and carry a label. | Only this one has a button in a cell, room for content in a cell and text in a cell. Only NzTableSelection can react to hover, and has a list item that can be pressed and show content. Not found in NzTableSelection: what it is for. |
| [NzTableFixedRow](ng-zorro-antd-nztablefixedrow.md) | ng-zorro-antd | Angular | 70.0 | Both are cells. Both can appear only sometimes, have a cell that can show content, and have room for content in a cell. | Only this one has text that can change a value, hold a value and carry a label. |
| [TableCell](../rhodist-pilot-bits-ui/docs-tablecell.md) | docs | Svelte | 55.4 | Both are cells. Both have a cell that can show content, and have room for content in a cell. | Only this one has text that can change a value, hold a value and carry a label. |
| [Td · docs](../rhodist-pilot-bits-ui/docs-td.md) | docs | Svelte | 55.4 | Both are cells. Both have a cell that can show content, and have room for content in a cell. | Only this one has text that can change a value, hold a value and carry a label. |
| [Td · naive-ui](../rhodist-pilot-naive-ui/naive-ui-td.md) | naive-ui | Vue | 72.4 | Both are cells. Both have a cell that can show content, and have room for content in a cell. | Only this one has text that can change a value, hold a value and carry a label. |
| [NzThSelection](ng-zorro-antd-nzthselection.md) | ng-zorro-antd | Angular | 60.9 | Both can appear only sometimes, and have text that can change a value, hold a value and carry a label. | This one is a cell and NzThSelection is a column header. Only this one has a button in a cell, room for content in a cell and text in a cell. Only NzThSelection has a column header that can show content, and has a list item that can be pressed and show content. |
| [NzCheckList](ng-zorro-antd-nzchecklist.md) | ng-zorro-antd | Angular | 70.2 | Both can appear only sometimes, and have text that can change a value, hold a value and show content. | Only this one has text that can carry a label, and has a button in a cell and room for content in a cell. Only NzCheckList has a heading that can show content, and has a button that can show content and be pressed. Not found in NzCheckList: what it is for. |
