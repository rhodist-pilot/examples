---
name: NzTableSorters
repository: rhodist-pilot/ng-zorro-antd
source: components/table/src/addon/sorters.component.ts
framework: Angular
written or installed: written
owner: none
score: 61.56
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - state coverage
  - test existence
  - tree shakability
  - usage examples
  - usage guidance
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzTableSorters

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTableSorters
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTableSorters"]{1.0000, 0.9333, 0.0000, 0.0000, 0.5952, 0.9167, 1.0000, 0.0000, 0.3334, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: sortDirections, sortOrder, contentTemplate. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 32304 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 6611 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["NzTableSorters"] --> u0["NzThAddOn"]
```

**Components built on NzTableSorters**

- [NzThAddOn](ng-zorro-antd-nzthaddon.md)

## Similarity

```mermaid
quadrantChart
    title NzTableSorters
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTableSorters: [0.93, 0.50] radius: 8, color: #1a7f37
    CardTimer: [0.57, 0.32]
    PriceTag: [0.57, 0.32]
    Search: [0.57, 0.48]
    SingleNumber: [0.57, 0.74]
    SlotMachineNumber: [0.57, 0.59]
    StatisticNumber: [0.57, 0.73]
    Checkbox: [0.54, 0.83]
    Code: [0.54, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CardTimer](../rhodist-pilot-bits-ui/docs-cardtimer.md) | docs | Svelte | 50.7 | Both can appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [PriceTag](../rhodist-pilot-acme-storefront/acme-storefront-pricetag.md) | @acme/storefront | Vue | 50.8 | Both can appear only sometimes, and have text that can show content. | Not found in this one: what it is for. |
| [Search](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-search-search.md) | docs | Svelte | 60.1 | Both can appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [SingleNumber](../rhodist-pilot-ant-design/antd-singlenumber.md) | antd | React | 75.9 | Both can appear only sometimes, and have text that can show content. | Not found in this one: what it is for. |
| [SlotMachineNumber](../rhodist-pilot-naive-ui/naive-ui-slotmachinenumber.md) | naive-ui | Vue | 67.2 | Both can appear only sometimes, and have text that can show content. | Not found in this one: what it is for. |
| [StatisticNumber](../rhodist-pilot-ant-design/antd-statisticnumber.md) | antd | React | 75.6 | Both can appear only sometimes, and have text that can show content. | Not found in this one: what it is for. |
| [Checkbox](../rhodist-pilot-spark-web/spark-ui-components-checkbox.md) | @spark-ui/components | React | 81.2 | Both can appear only sometimes, and have text that can show content. | Only Checkbox has room for content in text. Not found in this one: what it is for. |
| [Code](../rhodist-pilot-naive-ui/naive-ui-code.md) | naive-ui | Vue | 68.1 | Both can appear only sometimes, and have text that can show content. | Only Code has room for content in text. Not found in this one: what it is for. |
