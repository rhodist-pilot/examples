---
name: ProgressTracker
repository: rhodist-pilot/spark-web
source: packages/components/src/progress-tracker/ProgressTracker.tsx
framework: React
written or installed: written
owner: none
score: 85.71
findings:
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - Pagination
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ProgressTracker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ProgressTracker
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ProgressTracker"]{1.0000, 0.9524, 0.8611, 0.8000, 0.1667, 0.9167, 0.8819, 1.0000, 0.5556, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: intent, size, children, className, ref. _Effort: small._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ProgressTrackerContext"] --> c["ProgressTracker"]
  c --> u0["A11yProgressTracker"]
```

**Components built on ProgressTracker**

- [A11yProgressTracker](spark-a11yprogresstracker.md)

## Similarity

```mermaid
quadrantChart
    title ProgressTracker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ProgressTracker: [0.93, 0.50] radius: 8, color: #1a7f37
    Pagination: [0.77, 0.44]
    Dropdown.Items: [0.52, 0.35]
    Ol · docs: [0.52, 0.03]
    Ol · naive-ui: [0.52, 0.29]
    Ul · docs: [0.52, 0.03]
    Ul · naive-ui: [0.52, 0.29]
    Breadcrumb: [0.52, 0.34]
    Legend: [0.49, 0.30]
```

The most similar is Pagination. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Pagination](spark-ui-components-pagination.md) | @spark-ui/components | React | 82.1 | Both are navigations. Both have a list that can show content, and have a list in a navigation, room for content in a list and a navigation. | — |
| [Dropdown.Items](spark-ui-components-dropdown-items.md) | @spark-ui/components | React | 76.7 | Both have a list that can show content, and have room for content in a list. | This one is a navigation and Dropdown.Items is a list. Only this one has a list in a navigation. |
| [Ol · docs](../rhodist-pilot-bits-ui/docs-ol.md) | docs | Svelte | 55.4 | Both have a list that can show content, and have room for content in a list. | This one is a navigation and Ol · docs is a list. Only this one has a list in a navigation. |
| [Ol · naive-ui](../rhodist-pilot-naive-ui/naive-ui-ol.md) | naive-ui | Vue | 73.1 | Both have a list that can show content, and have room for content in a list. | This one is a navigation and Ol · naive-ui is a list. Only this one has a list in a navigation. |
| [Ul · docs](../rhodist-pilot-bits-ui/docs-ul.md) | docs | Svelte | 55.4 | Both have a list that can show content, and have room for content in a list. | This one is a navigation and Ul · docs is a list. Only this one has a list in a navigation. |
| [Ul · naive-ui](../rhodist-pilot-naive-ui/naive-ui-ul.md) | naive-ui | Vue | 73.1 | Both have a list that can show content, and have room for content in a list. | This one is a navigation and Ul · naive-ui is a list. Only this one has a list in a navigation. |
| [Breadcrumb](../rhodist-pilot-naive-ui/naive-ui-breadcrumb.md) | naive-ui | Vue | 76.0 | Both are navigations. Both have a list that can show content, and have a list in a navigation, room for content in a list and a navigation. | Only Breadcrumb has a navigation that can carry a label. |
| [Legend](../vendor-chart-kit/vendor-chart-kit-legend.md) | @vendor/chart-kit | React | 73.9 | Both have a list that can show content. | This one is a navigation and Legend is a list. Only this one has a list in a navigation and room for content in a list. |
