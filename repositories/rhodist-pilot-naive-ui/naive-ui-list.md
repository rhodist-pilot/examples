---
name: List
repository: rhodist-pilot/naive-ui
source: src/list/src/List.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 71.36
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - NavigationMenuList
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# List

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title List
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["List"]{1.0000, 0.9333, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: size, bordered, clickable, hoverable, showDivider. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 100.5 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 22425 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: size. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title List
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    List: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuList: [0.77, 0.38]
    Dropdown.Items: [0.70, 0.59]
    Ol · docs: [0.70, 0.23]
    Ol · naive-ui: [0.70, 0.53]
    Ul · docs: [0.70, 0.23]
    Ul · naive-ui: [0.70, 0.53]
    NzTimeline: [0.70, 0.45]
    Legend: [0.65, 0.54]
```

The most similar is NavigationMenuList. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavigationMenuList](../rhodist-pilot-bits-ui/bits-ui-navigationmenulist.md) | bits-ui | Svelte | 64.2 | Both are lists. Both can appear only sometimes, have a list that can show content, and have room for content in a list. | Only NavigationMenuList has room for content. |
| [Dropdown.Items](../rhodist-pilot-spark-web/spark-ui-components-dropdown-items.md) | @spark-ui/components | React | 76.7 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only this one can appear only sometimes. |
| [Ol · docs](../rhodist-pilot-bits-ui/docs-ol.md) | docs | Svelte | 55.4 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only this one can appear only sometimes. |
| [Ol · naive-ui](naive-ui-ol.md) | naive-ui | Vue | 73.1 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only this one can appear only sometimes. |
| [Ul · docs](../rhodist-pilot-bits-ui/docs-ul.md) | docs | Svelte | 55.4 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only this one can appear only sometimes. |
| [Ul · naive-ui](naive-ui-ul.md) | naive-ui | Vue | 73.1 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only this one can appear only sometimes. |
| [NzTimeline](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztimeline.md) | ng-zorro-antd | Angular | 68.6 | Both are lists. Both can appear only sometimes, and have a list that can show content. | Only this one has room for content in a list. Only NzTimeline has a list item in a list and room for content. |
| [Legend](../vendor-chart-kit/vendor-chart-kit-legend.md) | @vendor/chart-kit | React | 73.9 | Both are lists. Both have a list that can show content. | Only this one can appear only sometimes, and has room for content in a list. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
