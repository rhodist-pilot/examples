---
name: CdkTable
repository: angular/components
source: fesm2022/table.mjs
framework: Angular
written or installed: installed
owner: none
score: 87.06
findings:
  - error containment
  - import hygiene
  - input defaults
  - loading state handling
  - null tolerance
  - semantic elements
  - simple functions
  - small files
very similar components: none
component version: 22.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CdkTable

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CdkTable
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["CdkTable"]{0.8889, 1.0000, 0.8571, 1.0000, 1.0000, 0.6500, 1.0000, 0.0833, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **File size.** The component is 2597 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 18 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 151.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 20.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title CdkTable
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CdkTable: [0.93, 0.50] radius: 8, color: #1a7f37
    CalendarGridBody: [0.60, 0.05]
    CalendarGridHead: [0.60, 0.05]
    NzTfootSummary: [0.59, 0.32]
    TableBody: [0.51, 0.03]
    TableFooter: [0.51, 0.03]
    TableHeader: [0.51, 0.03]
    Tbody: [0.51, 0.26]
    Thead: [0.51, 0.26]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CalendarGridBody](../rhodist-pilot-bits-ui/bits-ui-calendargridbody.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have a row group that can show content, and have room for content. | Only CalendarGridBody has room for content in a row group. Not found in this one: what it is for. |
| [CalendarGridHead](../rhodist-pilot-bits-ui/bits-ui-calendargridhead.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have a row group that can show content, and have room for content. | Only CalendarGridHead has room for content in a row group. Not found in this one: what it is for. |
| [NzTfootSummary](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztfootsummary.md) | ng-zorro-antd | Angular | 76.0 | Both can appear only sometimes, and have a row group that can show content. | Only this one has room for content. Only NzTfootSummary has room for content in a row group. Not found in this one: what it is for. |
| [TableBody](../rhodist-pilot-bits-ui/docs-tablebody.md) | docs | Svelte | 55.4 | Both have a row group that can show content. | Only this one can appear only sometimes, and has room for content. Only TableBody has room for content in a row group. Not found in this one: what it is for. |
| [TableFooter](../rhodist-pilot-bits-ui/docs-tablefooter.md) | docs | Svelte | 55.4 | Both have a row group that can show content. | Only this one can appear only sometimes, and has room for content. Only TableFooter has room for content in a row group. Not found in this one: what it is for. |
| [TableHeader](../rhodist-pilot-bits-ui/docs-tableheader.md) | docs | Svelte | 55.4 | Both have a row group that can show content. | Only this one can appear only sometimes, and has room for content. Only TableHeader has room for content in a row group. Not found in this one: what it is for. |
| [Tbody](../rhodist-pilot-naive-ui/naive-ui-tbody.md) | naive-ui | Vue | 72.4 | Both have a row group that can show content. | Only this one can appear only sometimes, and has room for content. Only Tbody has room for content in a row group. Not found in this one: what it is for. |
| [Thead](../rhodist-pilot-naive-ui/naive-ui-thead.md) | naive-ui | Vue | 72.4 | Both have a row group that can show content. | Only this one can appear only sometimes, and has room for content. Only Thead has room for content in a row group. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
