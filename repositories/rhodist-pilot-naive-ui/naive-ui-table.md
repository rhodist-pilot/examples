---
name: Table
repository: rhodist-pilot/naive-ui
source: src/table/src/Table.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 71.06
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - Table · docs
  - Table · docs
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Table

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Table
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Table"]{1.0000, 0.9167, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.8333, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: bordered, bottomBordered, singleLine, striped, singleColumn, size. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 100.5 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 24.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: size. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Table
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Table · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Table · docs: [0.80, 0.24]
    Table · docs: [0.80, 0.24]
    NzTableContent: [0.52, 0.48]
    NzTableInnerDefault: [0.25, 0.46]
    Descriptions · antd: [0.20, 0.68]
    Descriptions · naive-ui: [0.19, 0.42]
    NzDescriptions: [0.19, 0.50]
    TableRoot: [0.17, 0.41]
```

The most similar is Table · docs. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Table · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-markdown-table-table.md) | docs | Svelte | 55.4 | Both are tables. Both have a table that can show content, and have room for content in a table. | — |
| [Table · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-ui-table-table-table.md) | docs | Svelte | 55.4 | Both are tables. Both have a table that can show content, and have room for content in a table. | — |
| [NzTableContent](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztablecontent.md) | ng-zorro-antd | Angular | 69.7 | Both are tables. Both have a table that can show content, and have room for content in a table. | Only NzTableContent can appear only sometimes, has a row group that can show content, and has a row group in a table. |
| [NzTableInnerDefault](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztableinnerdefault.md) | ng-zorro-antd | Angular | 68.8 | Both are tables. Both have a table. | Only this one has a table that can show content, and has room for content in a table. |
| [Descriptions · antd](../rhodist-pilot-ant-design/antd-descriptions.md) | antd | React | 81.7 | Both are tables. Both can show content, and have a table. | Only this one has a table that can show content, and has room for content in a table. Only Descriptions · antd has text that can show content, and has text in a row and a row group in a table. |
| [Descriptions · naive-ui](naive-ui-descriptions.md) | naive-ui | Vue | 66.3 | Both are tables. Both can show content, and have a table. | Only this one has a table that can show content, and has room for content in a table. Only Descriptions · naive-ui has a row that can show content, and has a cell in a row and a row group in a table. |
| [NzDescriptions](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdescriptions.md) | ng-zorro-antd | Angular | 71.3 | Both are tables. Both can show content, and have a table. | Only this one has a table that can show content, and has room for content in a table. Only NzDescriptions has a cell that can span rows or columns and show content, and has text that can show content. |
| [TableRoot](../rhodist-pilot-spark-web/spark-ui-components-tableroot.md) | @spark-ui/components | React | 65.5 | Both are tables. Both can show content, and have a table. | Only this one has a table that can show content, and has room for content in a table. Only TableRoot has a row that can take focus and be pressed, and has a cell that can span rows or columns. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
