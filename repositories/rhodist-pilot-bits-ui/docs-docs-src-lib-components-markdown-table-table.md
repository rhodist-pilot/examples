---
name: Table
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/markdown/table.svelte
framework: Svelte
written or installed: written
owner: none
score: 55.42
findings:
  - changelog
  - component description
  - edge case coverage
  - element access
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - Table · docs
  - Table · naive-ui
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Table

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Table
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Table"]{1.0000, 0.2000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: class, children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: class, children. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Bundle size.** The raw bundle is 101129 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 106.5 KB of code from outside its repository, most of it from tailwind-merge, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 8992 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Table
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Table · docs: [0.93, 0.50] radius: 8, color: #1a7f37
    Table · docs: [0.80, 0.50]
    Table · naive-ui: [0.80, 0.76]
    NzTableContent: [0.52, 0.74]
    NzTableInnerDefault: [0.25, 0.72]
    Descriptions · antd: [0.20, 0.94]
    Descriptions · naive-ui: [0.19, 0.68]
    NzDescriptions: [0.19, 0.76]
    TableRoot: [0.17, 0.67]
```

The most similar is Table · docs. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Table · docs](docs-docs-src-lib-components-ui-table-table-table.md) | docs | Svelte | 55.4 | Both are tables. Both have a table that can show content, and have room for content in a table. | — |
| [Table · naive-ui](../rhodist-pilot-naive-ui/naive-ui-table.md) | naive-ui | Vue | 71.1 | Both are tables. Both have a table that can show content, and have room for content in a table. | — |
| [NzTableContent](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztablecontent.md) | ng-zorro-antd | Angular | 69.7 | Both are tables. Both have a table that can show content, and have room for content in a table. | Only NzTableContent can appear only sometimes, has a row group that can show content, and has a row group in a table. |
| [NzTableInnerDefault](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztableinnerdefault.md) | ng-zorro-antd | Angular | 68.8 | Both are tables. Both have a table. | Only this one has a table that can show content, and has room for content in a table. |
| [Descriptions · antd](../rhodist-pilot-ant-design/antd-descriptions.md) | antd | React | 81.7 | Both are tables. Both can show content, and have a table. | Only this one has a table that can show content, and has room for content in a table. Only Descriptions · antd has text that can show content, and has text in a row and a row group in a table. |
| [Descriptions · naive-ui](../rhodist-pilot-naive-ui/naive-ui-descriptions.md) | naive-ui | Vue | 66.3 | Both are tables. Both can show content, and have a table. | Only this one has a table that can show content, and has room for content in a table. Only Descriptions · naive-ui has a row that can show content, and has a cell in a row and a row group in a table. |
| [NzDescriptions](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdescriptions.md) | ng-zorro-antd | Angular | 71.3 | Both are tables. Both can show content, and have a table. | Only this one has a table that can show content, and has room for content in a table. Only NzDescriptions has a cell that can span rows or columns and show content, and has text that can show content. |
| [TableRoot](../rhodist-pilot-spark-web/spark-ui-components-tableroot.md) | @spark-ui/components | React | 65.5 | Both are tables. Both can show content, and have a table. | Only this one has a table that can show content, and has room for content in a table. Only TableRoot has a row that can take focus and be pressed, and has a cell that can span rows or columns. |
