---
name: ScrollNumber
repository: rhodist-pilot/ant-design
source: components/badge/ScrollNumber.tsx
framework: React
written or installed: written
owner: none
score: 75.07
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - usage examples
  - usage guidance
very similar components:
  - Badge
  - PriceTag
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ScrollNumber

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ScrollNumber
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ScrollNumber"]{1.0000, 0.8572, 0.2143, 0.5800, 0.5000, 1.0000, 1.0000, 0.8000, 0.1875, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, motionClassName, count, children, component, style, title, show. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 59553 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 295.2 KB of code from outside its repository, most of it from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10517 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SingleNumber"] --> c["ScrollNumber"]
  c --> u0["Badge"]
```

**Components built on ScrollNumber**

- [Badge](antd-badge.md)

## Similarity

```mermaid
quadrantChart
    title ScrollNumber
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ScrollNumber: [0.93, 0.50] radius: 8, color: #1a7f37
    PriceTag · fixture/installed-storefront: [0.82, 0.45]
    Badge: [0.79, 0.57]
    CartBadge: [0.56, 0.33]
    PriceTag · acme/storefront: [0.49, 0.10]
    SingleNumber: [0.49, 0.51]
    SlotMachineNumber: [0.49, 0.37]
    StatisticNumber: [0.49, 0.51]
    Checkbox: [0.46, 0.60]
```

The most similar is PriceTag · @fixture/installed-storefront. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PriceTag · @fixture/installed-storefront](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both are text. Both can appear only sometimes, and have text that can carry a label and show content. | — |
| [Badge](antd-badge.md) | antd | React | 79.1 | Both are text. Both can appear only sometimes, and have text that can carry a label and show content. | Only Badge has room for content in text. |
| [CartBadge](../rhodist-pilot-acme-storefront/acme-storefront-cartbadge.md) | @acme/storefront | Vue | 65.1 | Both are text. Both can appear only sometimes, and have text that can carry a label and show content. | Only CartBadge has text that can be hidden, and has room for content in text. |
| [PriceTag · @acme/storefront](../rhodist-pilot-acme-storefront/acme-storefront-pricetag.md) | @acme/storefront | Vue | 50.8 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can carry a label. |
| [SingleNumber](antd-singlenumber.md) | antd | React | 75.9 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can carry a label. |
| [SlotMachineNumber](../rhodist-pilot-naive-ui/naive-ui-slotmachinenumber.md) | naive-ui | Vue | 67.2 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can carry a label. |
| [StatisticNumber](antd-statisticnumber.md) | antd | React | 75.6 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can carry a label. |
| [Checkbox](../rhodist-pilot-spark-web/spark-ui-components-checkbox.md) | @spark-ui/components | React | 81.2 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can carry a label. Only Checkbox has room for content in text. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
