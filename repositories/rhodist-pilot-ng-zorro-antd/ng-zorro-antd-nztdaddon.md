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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzChecked, nzDisabled, nzIndeterminate, nzLabel, nzIndentSize, nzShowExpand, nzShowCheckbox, nzExpand, nzExpandIcon, onNzCheckedChange, onNzExpandChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 59250 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10410 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: nzChecked, nzDisabled, nzIndeterminate, nzIndentSize, nzShowExpand, nzShowCheckbox, nzExpand. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
