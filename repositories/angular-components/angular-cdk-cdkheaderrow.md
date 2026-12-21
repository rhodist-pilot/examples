---
name: CdkHeaderRow
repository: angular/components
source: fesm2022/table.mjs
framework: Angular
written or installed: installed
owner: none
score: 76.22
findings:
  - component description
  - composed content
  - error containment
  - import hygiene
  - loading state handling
  - simple functions
  - small files
very similar components:
  - CdkFooterRow
  - CdkRow
  - ComboboxRow
component version: 22.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# CdkHeaderRow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CdkHeaderRow
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["CdkHeaderRow"]{1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.6500, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **File size.** The component is 2597 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 18. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Performance

- **Bundle size.** The raw bundle is 151177 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 20168 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title CdkHeaderRow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CdkHeaderRow: [0.93, 0.50] radius: 8, color: #1a7f37
    CdkFooterRow: [0.79, 0.50]
    CdkRow: [0.79, 0.50]
    ComboboxRow: [0.79, 0.63]
    TableRow: [0.74, 0.15]
    Tr · docs: [0.74, 0.15]
    Tr · naive-ui: [0.74, 0.44]
    CalendarGridRow: [0.67, 0.23]
    Descriptions: [0.45, 0.33]
```

The most similar is CdkFooterRow. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CdkFooterRow](angular-cdk-cdkfooterrow.md) | @angular/cdk | Angular | 76.2 | Both are rows. Both have a row that can show content. | — |
| [CdkRow](angular-cdk-cdkrow.md) | @angular/cdk | Angular | 76.2 | Both are rows. Both have a row that can show content. | — |
| [ComboboxRow](../mui-base-ui/base-ui-react-comboboxrow.md) | @base-ui/react | React | 84.0 | Both are rows. Both have a row that can show content. | — |
| [TableRow](../rhodist-pilot-bits-ui/docs-tablerow.md) | docs | Svelte | 55.4 | Both are rows. Both have a row that can show content. | Only TableRow has room for content in a row. |
| [Tr · docs](../rhodist-pilot-bits-ui/docs-tr.md) | docs | Svelte | 55.4 | Both are rows. Both have a row that can show content. | Only Tr · docs has room for content in a row. |
| [Tr · naive-ui](../rhodist-pilot-naive-ui/naive-ui-tr.md) | naive-ui | Vue | 72.4 | Both are rows. Both have a row that can show content. | Only Tr · naive-ui has room for content in a row. |
| [CalendarGridRow](../rhodist-pilot-bits-ui/bits-ui-calendargridrow.md) | bits-ui | Svelte | 60.2 | Both are rows. Both have a row that can show content. | Only CalendarGridRow can appear only sometimes, and has room for content in a row and room for content. |
| [Descriptions](../rhodist-pilot-naive-ui/naive-ui-descriptions.md) | naive-ui | Vue | 66.3 | Both have a row that can show content. | This one is a row and Descriptions is a table. Only Descriptions has a cell in a row, a row group in a table and a row in a row group. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
