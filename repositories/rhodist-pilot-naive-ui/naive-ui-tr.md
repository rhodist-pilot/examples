---
name: Tr
repository: rhodist-pilot/naive-ui
source: src/table/src/Tr.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 72.44
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - TableRow
  - Tr · docs
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Tr

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tr
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["Tr"]{1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title Tr
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tr · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    TableRow: [0.79, 0.22]
    Tr · docs: [0.79, 0.22]
    CdkFooterRow: [0.74, 0.56]
    CdkHeaderRow: [0.74, 0.56]
    CdkRow: [0.74, 0.56]
    ComboboxRow: [0.74, 0.69]
    CalendarGridRow: [0.72, 0.30]
    Descriptions: [0.45, 0.40]
```

The most similar is TableRow. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TableRow](../rhodist-pilot-bits-ui/docs-tablerow.md) | docs | Svelte | 55.4 | Both are rows. Both have a row that can show content, and have room for content in a row. | — |
| [Tr · docs](../rhodist-pilot-bits-ui/docs-tr.md) | docs | Svelte | 55.4 | Both are rows. Both have a row that can show content, and have room for content in a row. | — |
| [CdkFooterRow](../angular-components/angular-cdk-cdkfooterrow.md) | @angular/cdk | Angular | 76.2 | Both are rows. Both have a row that can show content. | Only this one has room for content in a row. |
| [CdkHeaderRow](../angular-components/angular-cdk-cdkheaderrow.md) | @angular/cdk | Angular | 76.2 | Both are rows. Both have a row that can show content. | Only this one has room for content in a row. |
| [CdkRow](../angular-components/angular-cdk-cdkrow.md) | @angular/cdk | Angular | 76.2 | Both are rows. Both have a row that can show content. | Only this one has room for content in a row. |
| [ComboboxRow](../mui-base-ui/base-ui-react-comboboxrow.md) | @base-ui/react | React | 84.0 | Both are rows. Both have a row that can show content. | Only this one has room for content in a row. |
| [CalendarGridRow](../rhodist-pilot-bits-ui/bits-ui-calendargridrow.md) | bits-ui | Svelte | 60.2 | Both are rows. Both have a row that can show content, and have room for content in a row. | Only CalendarGridRow can appear only sometimes, and has room for content. |
| [Descriptions](naive-ui-descriptions.md) | naive-ui | Vue | 66.3 | Both have a row that can show content. | This one is a row and Descriptions is a table. Only this one has room for content in a row. Only Descriptions has a cell in a row, a row group in a table and a row in a row group. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
