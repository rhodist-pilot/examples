---
name: CdkTextColumn
repository: angular/components
source: fesm2022/table.mjs
framework: Angular
written or installed: installed
owner: none
score: 85.35
findings:
  - composed content
  - error containment
  - import hygiene
  - input defaults
  - loading state handling
  - null tolerance
  - simple functions
  - small files
very similar components: none
component version: 22.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CdkTextColumn

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CdkTextColumn
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["CdkTextColumn"]{1.0000, 0.8000, 1.0000, 1.0000, 0.6500, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **File size.** The component is 2597 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 18 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 151.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 20.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title CdkTextColumn
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CdkTextColumn: [0.93, 0.50] radius: 8, color: #1a7f37
    TableHead: [0.49, 0.03]
    Th · docs: [0.49, 0.03]
    Th · naive-ui: [0.49, 0.28]
    CalendarHeadCell: [0.46, 0.08]
    TableCell: [0.34, 0.03]
    Td · docs: [0.34, 0.03]
    Td · naive-ui: [0.34, 0.28]
    NzTableFixedRow: [0.32, 0.24]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TableHead](../rhodist-pilot-bits-ui/docs-tablehead.md) | docs | Svelte | 55.4 | Both are column headers. Both have a column header that can show content. | Only this one has a cell that can show content. Only TableHead has room for content in a column header. |
| [Th · docs](../rhodist-pilot-bits-ui/docs-th.md) | docs | Svelte | 55.4 | Both are column headers. Both have a column header that can show content. | Only this one has a cell that can show content. Only Th · docs has room for content in a column header. |
| [Th · naive-ui](../rhodist-pilot-naive-ui/naive-ui-th.md) | naive-ui | Vue | 72.4 | Both are column headers. Both have a column header that can show content. | Only this one has a cell that can show content. Only Th · naive-ui has room for content in a column header. |
| [CalendarHeadCell](../rhodist-pilot-bits-ui/bits-ui-calendarheadcell.md) | bits-ui | Svelte | 60.2 | Both are column headers. Both have a column header that can show content. | Only this one has a cell that can show content. Only CalendarHeadCell can appear only sometimes, and has room for content in a column header and room for content. |
| [TableCell](../rhodist-pilot-bits-ui/docs-tablecell.md) | docs | Svelte | 55.4 | Both have a cell that can show content. | This one is a column header and TableCell is a cell. Only this one has a column header that can show content. Only TableCell has room for content in a cell. |
| [Td · docs](../rhodist-pilot-bits-ui/docs-td.md) | docs | Svelte | 55.4 | Both have a cell that can show content. | This one is a column header and Td · docs is a cell. Only this one has a column header that can show content. Only Td · docs has room for content in a cell. |
| [Td · naive-ui](../rhodist-pilot-naive-ui/naive-ui-td.md) | naive-ui | Vue | 72.4 | Both have a cell that can show content. | This one is a column header and Td · naive-ui is a cell. Only this one has a column header that can show content. Only Td · naive-ui has room for content in a cell. |
| [NzTableFixedRow](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztablefixedrow.md) | ng-zorro-antd | Angular | 70.0 | Both have a cell that can show content. | This one is a column header and NzTableFixedRow is a cell. Only this one has a column header that can show content. Only NzTableFixedRow can appear only sometimes, and has room for content in a cell. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
