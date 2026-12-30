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
rhodist version: source-253f0ffe9790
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 35.2 KB of code from outside its repository, mostly from @zag-js/utils, @zag-js/react, @zag-js/core. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: index, children, className, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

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
