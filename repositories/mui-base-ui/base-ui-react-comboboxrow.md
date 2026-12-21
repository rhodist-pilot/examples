---
name: ComboboxRow
repository: mui/base-ui
source: combobox/row/ComboboxRow.mjs
framework: React
written or installed: installed
author: MUI Team
score: 84.02
findings:
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
  - semantic elements
very similar components:
  - CdkFooterRow
  - CdkHeaderRow
  - CdkRow
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ComboboxRow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxRow
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ComboboxRow"]{0.6667, 1.0000, 0.8000, 1.0000, 0.8572, 0.9167, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `ComboboxRow.mjs:17`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxRow.mjs:18`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxRow.mjs:19`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  p0["ComboboxRowContext.Provider"] --> c["ComboboxRow"]
```

## Similarity

```mermaid
quadrantChart
    title ComboboxRow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxRow: [0.93, 0.50] radius: 8, color: #1a7f37
    CdkFooterRow: [0.79, 0.37]
    CdkHeaderRow: [0.79, 0.37]
    CdkRow: [0.79, 0.37]
    TableRow: [0.74, 0.03]
    Tr · docs: [0.74, 0.03]
    Tr · naive-ui: [0.74, 0.31]
    CalendarGridRow: [0.67, 0.10]
    Descriptions: [0.45, 0.20]
```

The most similar is CdkFooterRow. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CdkFooterRow](../angular-components/angular-cdk-cdkfooterrow.md) | @angular/cdk | Angular | 76.2 | Both are rows. Both have a row that can show content. | — |
| [CdkHeaderRow](../angular-components/angular-cdk-cdkheaderrow.md) | @angular/cdk | Angular | 76.2 | Both are rows. Both have a row that can show content. | — |
| [CdkRow](../angular-components/angular-cdk-cdkrow.md) | @angular/cdk | Angular | 76.2 | Both are rows. Both have a row that can show content. | — |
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
