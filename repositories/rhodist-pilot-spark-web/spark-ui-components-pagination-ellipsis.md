---
name: Pagination.Ellipsis
repository: rhodist-pilot/spark-web
source: packages/components/src/pagination/PaginationEllipsis.tsx
framework: React
written or installed: written
owner: none
score: 79.9
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Pagination.Ellipsis

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Pagination.Ellipsis
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Pagination.Ellipsis"]{1.0000, 0.8333, 0.5625, 0.7400, 0.1667, 1.0000, 0.8819, 1.0000, 0.3333, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 35.2 KB of code from outside its repository, most of it from @zag-js/utils, @zag-js/react, @zag-js/core. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: index, children, className, ref. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Pagination.Ellipsis"] --> u0["A11yPagination"]
```

**Components built on Pagination.Ellipsis**

- [A11yPagination](spark-a11ypagination.md)

## Similarity

```mermaid
quadrantChart
    title Pagination.Ellipsis
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Pagination.Ellipsis: [0.93, 0.50] radius: 8, color: #1a7f37
    WaTimelineItem: [0.44, 0.47]
    IconButtonNestedSlottable: [0.43, 0.03]
    Badge · acme/react: [0.43, 0.03]
    Badge · docs: [0.43, 0.09]
    Badge · fixture/feature-react-wrapper: [0.43, 0.60]
    Blockquote · docs: [0.43, 0.09]
    Blockquote · naive-ui: [0.43, 0.39]
    Chip.Content: [0.43, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaTimelineItem](../rhodist-pilot-webawesome/awesome-me-webawesome-watimelineitem.md) | @awesome.me/webawesome | Lit | 78.2 | Both are list items. Both have text that can show content, and have a list item, text in a list item and room for content in text. | Only WaTimelineItem has text that can be hidden. |
| [IconButtonNestedSlottable](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-iconbuttonnestedslottable.md) | @repo/ssr-testing | React | 50.2 | Both have text that can show content. | Only this one has room for content in text. Not found in IconButtonNestedSlottable: what it is for. |
| [Badge · @acme/react](../rhodist-pilot-acme-design-system/acme-react-badge.md) | @acme/react | React | 51.8 | Both have text that can show content, and have room for content in text. | This one is a list item and Badge · @acme/react is text. Only this one has text in a list item. |
| [Badge · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-ui-badge-badge.md) | docs | Svelte | 55.4 | Both have text that can show content, and have room for content in text. | Only this one has a list item and text in a list item. Only Badge · docs has text. Not found in Badge · docs: what it is for. |
| [Badge · @fixture/feature-react-wrapper](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badge.md) | @fixture/feature-react-wrapper | React | 85.8 | Both have text that can show content, and have room for content in text. | This one is a list item and Badge · @fixture/feature-react-wrapper is text. Only this one has text in a list item. |
| [Blockquote · docs](../rhodist-pilot-bits-ui/docs-blockquote.md) | docs | Svelte | 55.4 | Both have text that can show content, and have room for content in text. | Only this one has a list item and text in a list item. Only Blockquote · docs has text. Not found in Blockquote · docs: what it is for. |
| [Blockquote · naive-ui](../rhodist-pilot-naive-ui/naive-ui-blockquote.md) | naive-ui | Vue | 73.1 | Both have text that can show content, and have room for content in text. | Only this one has a list item and text in a list item. Only Blockquote · naive-ui has text. Not found in Blockquote · naive-ui: what it is for. |
| [Chip.Content](spark-ui-components-chip-content.md) | @spark-ui/components | React | 77.4 | Both have text that can show content, and have room for content in text. | This one is a list item and Chip.Content is text. Only this one has text in a list item. |
