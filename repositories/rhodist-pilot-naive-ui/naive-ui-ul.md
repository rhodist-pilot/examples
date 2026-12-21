---
name: Ul
repository: rhodist-pilot/naive-ui
source: src/typography/src/ul.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 73.06
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - Dropdown.Items
  - Ol · docs
  - Ol · naive-ui
  - Ul · docs
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Ul

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Ul
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Ul"]{1.0000, 1.0000, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: alignText. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 100.3 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 18806 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Ul
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Ul · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Dropdown.Items: [0.77, 0.56]
    Ol · docs: [0.77, 0.21]
    Ol · naive-ui: [0.77, 0.50]
    Ul · docs: [0.77, 0.21]
    Legend: [0.71, 0.51]
    List: [0.70, 0.47]
    NavigationMenuList: [0.68, 0.35]
    NzTimeline: [0.61, 0.43]
```

The most similar is Dropdown.Items. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Dropdown.Items](../rhodist-pilot-spark-web/spark-ui-components-dropdown-items.md) | @spark-ui/components | React | 76.7 | Both are lists. Both have a list that can show content, and have room for content in a list. | — |
| [Ol · docs](../rhodist-pilot-bits-ui/docs-ol.md) | docs | Svelte | 55.4 | Both are lists. Both have a list that can show content, and have room for content in a list. | — |
| [Ol · naive-ui](naive-ui-ol.md) | naive-ui | Vue | 73.1 | Both are lists. Both have a list that can show content, and have room for content in a list. | — |
| [Ul · docs](../rhodist-pilot-bits-ui/docs-ul.md) | docs | Svelte | 55.4 | Both are lists. Both have a list that can show content, and have room for content in a list. | — |
| [Legend](../vendor-chart-kit/vendor-chart-kit-legend.md) | @vendor/chart-kit | React | 73.9 | Both are lists. Both have a list that can show content. | Only this one has room for content in a list. |
| [List](naive-ui-list.md) | naive-ui | Vue | 71.4 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only List can appear only sometimes. |
| [NavigationMenuList](../rhodist-pilot-bits-ui/bits-ui-navigationmenulist.md) | bits-ui | Svelte | 64.2 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only NavigationMenuList can appear only sometimes, and has room for content. |
| [NzTimeline](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztimeline.md) | ng-zorro-antd | Angular | 68.6 | Both are lists. Both have a list that can show content. | Only this one has room for content in a list. Only NzTimeline can appear only sometimes, and has a list item in a list and room for content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
