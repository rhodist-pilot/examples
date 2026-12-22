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
rhodist version: source-28849daf2d67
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

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **File size.** The component is 2597 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 18. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 151177 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 20168 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
