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
rhodist version: source-104857db1256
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

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **File size.** The component is 2597 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 18 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Performance

- **Bundle size.** The component's code is 151.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 20.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title CdkHeaderRow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CdkHeaderRow: [0.93, 0.50] radius: 8, color: #1a7f37
    CdkFooterRow: [0.79, 0.50]
    CdkRow: [0.79, 0.50]
    ComboboxRow: [0.79, 0.65]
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
| [ComboboxRow](../mui-base-ui/base-ui-react-comboboxrow.md) | @base-ui/react | React | 85.0 | Both are rows. Both have a row that can show content. | — |
| [TableRow](../rhodist-pilot-bits-ui/docs-tablerow.md) | docs | Svelte | 55.4 | Both are rows. Both have a row that can show content. | Only TableRow has room for content in a row. |
| [Tr · docs](../rhodist-pilot-bits-ui/docs-tr.md) | docs | Svelte | 55.4 | Both are rows. Both have a row that can show content. | Only Tr · docs has room for content in a row. |
| [Tr · naive-ui](../rhodist-pilot-naive-ui/naive-ui-tr.md) | naive-ui | Vue | 72.4 | Both are rows. Both have a row that can show content. | Only Tr · naive-ui has room for content in a row. |
| [CalendarGridRow](../rhodist-pilot-bits-ui/bits-ui-calendargridrow.md) | bits-ui | Svelte | 60.2 | Both are rows. Both have a row that can show content. | Only CalendarGridRow can appear only sometimes, and has room for content in a row and room for content. |
| [Descriptions](../rhodist-pilot-naive-ui/naive-ui-descriptions.md) | naive-ui | Vue | 66.3 | Both have a row that can show content. | This one is a row and Descriptions is a table. Only Descriptions has a cell in a row, a row group in a table and a row in a row group. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
