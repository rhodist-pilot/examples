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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: bordered, bottomBordered, singleLine, striped, singleColumn, size. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 100.5 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 24836 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: size. _Effort: medium._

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
