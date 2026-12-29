---
name: Pagination
repository: rhodist-pilot/spark-web
source: packages/components/src/pagination/Pagination.tsx
framework: React
written or installed: written
owner: none
score: 82.1
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - ProgressTracker
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Pagination

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Pagination
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Pagination"]{1.0000, 0.7667, 0.7014, 0.8000, 0.1667, 1.0000, 0.8819, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, onPageChange, noEllipsis, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["PaginationProvider"] --> c["Pagination"]
  p1["PaginationWrapper"] --> c
  c --> u0["A11yPagination"]
```

**Components built on Pagination**

- [A11yPagination](spark-a11ypagination.md)

## Similarity

```mermaid
quadrantChart
    title Pagination
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Pagination: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressTracker: [0.77, 0.56]
    Dropdown.Items: [0.52, 0.41]
    Ol · docs: [0.52, 0.06]
    Ol · naive-ui: [0.52, 0.35]
    Ul · docs: [0.52, 0.06]
    Ul · naive-ui: [0.52, 0.35]
    Breadcrumb: [0.52, 0.40]
    Legend: [0.49, 0.36]
```

The most similar is ProgressTracker. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ProgressTracker](spark-ui-components-progresstracker.md) | @spark-ui/components | React | 85.7 | Both are navigations. Both have a list that can show content, and have a list in a navigation, room for content in a list and a navigation. | — |
| [Dropdown.Items](spark-ui-components-dropdown-items.md) | @spark-ui/components | React | 76.7 | Both have a list that can show content, and have room for content in a list. | This one is a navigation and Dropdown.Items is a list. Only this one has a list in a navigation. |
| [Ol · docs](../rhodist-pilot-bits-ui/docs-ol.md) | docs | Svelte | 55.4 | Both have a list that can show content, and have room for content in a list. | This one is a navigation and Ol · docs is a list. Only this one has a list in a navigation. |
| [Ol · naive-ui](../rhodist-pilot-naive-ui/naive-ui-ol.md) | naive-ui | Vue | 73.1 | Both have a list that can show content, and have room for content in a list. | This one is a navigation and Ol · naive-ui is a list. Only this one has a list in a navigation. |
| [Ul · docs](../rhodist-pilot-bits-ui/docs-ul.md) | docs | Svelte | 55.4 | Both have a list that can show content, and have room for content in a list. | This one is a navigation and Ul · docs is a list. Only this one has a list in a navigation. |
| [Ul · naive-ui](../rhodist-pilot-naive-ui/naive-ui-ul.md) | naive-ui | Vue | 73.1 | Both have a list that can show content, and have room for content in a list. | This one is a navigation and Ul · naive-ui is a list. Only this one has a list in a navigation. |
| [Breadcrumb](../rhodist-pilot-naive-ui/naive-ui-breadcrumb.md) | naive-ui | Vue | 76.0 | Both are navigations. Both have a list that can show content, and have a list in a navigation, room for content in a list and a navigation. | Only Breadcrumb has a navigation that can carry a label. |
| [Legend](../vendor-chart-kit/vendor-chart-kit-legend.md) | @vendor/chart-kit | React | 73.9 | Both have a list that can show content. | This one is a navigation and Legend is a list. Only this one has a list in a navigation and room for content in a list. |
