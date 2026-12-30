---
name: Tbody
repository: rhodist-pilot/naive-ui
source: src/table/src/Tbody.tsx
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
  - TableBody
  - TableFooter
  - TableHeader
  - Thead
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Tbody

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tbody
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["Tbody"]{1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title Tbody
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tbody: [0.93, 0.50] radius: 8, color: #1a7f37
    TableBody: [0.78, 0.22]
    TableFooter: [0.78, 0.22]
    TableHeader: [0.78, 0.22]
    Thead: [0.78, 0.50]
    NzTfootSummary: [0.72, 0.56]
    CalendarGridBody: [0.71, 0.30]
    CalendarGridHead: [0.71, 0.30]
    CdkTable: [0.51, 0.74]
```

The most similar is TableBody. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TableBody](../rhodist-pilot-bits-ui/docs-tablebody.md) | docs | Svelte | 55.4 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | — |
| [TableFooter](../rhodist-pilot-bits-ui/docs-tablefooter.md) | docs | Svelte | 55.4 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | — |
| [TableHeader](../rhodist-pilot-bits-ui/docs-tableheader.md) | docs | Svelte | 55.4 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | — |
| [Thead](naive-ui-thead.md) | naive-ui | Vue | 72.4 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | — |
| [NzTfootSummary](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztfootsummary.md) | ng-zorro-antd | Angular | 76.0 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | Only NzTfootSummary can appear only sometimes. |
| [CalendarGridBody](../rhodist-pilot-bits-ui/bits-ui-calendargridbody.md) | bits-ui | Svelte | 60.2 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | Only CalendarGridBody can appear only sometimes, and has room for content. |
| [CalendarGridHead](../rhodist-pilot-bits-ui/bits-ui-calendargridhead.md) | bits-ui | Svelte | 60.2 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | Only CalendarGridHead can appear only sometimes, and has room for content. |
| [CdkTable](../angular-components/angular-cdk-cdktable.md) | @angular/cdk | Angular | 87.1 | Both have a row group that can show content. | Only this one has room for content in a row group. Only CdkTable can appear only sometimes, and has room for content. Not found in CdkTable: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
