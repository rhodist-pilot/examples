---
name: Ol
repository: rhodist-pilot/naive-ui
source: src/typography/src/ol.tsx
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
  - Ul · docs
  - Ul · naive-ui
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Ol

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Ol
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Ol"]{1.0000, 1.0000, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: alignText. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 100.3 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 18.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Ol
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Ol · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Dropdown.Items: [0.77, 0.56]
    Ol · docs: [0.77, 0.21]
    Ul · docs: [0.77, 0.21]
    Ul · naive-ui: [0.77, 0.50]
    Legend: [0.71, 0.51]
    List: [0.70, 0.47]
    NavigationMenuList: [0.68, 0.35]
    NzTimeline: [0.61, 0.46]
```

The most similar is Dropdown.Items. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Dropdown.Items](../rhodist-pilot-spark-web/spark-ui-components-dropdown-items.md) | @spark-ui/components | React | 76.7 | Both are lists. Both have a list that can show content, and have room for content in a list. | — |
| [Ol · docs](../rhodist-pilot-bits-ui/docs-ol.md) | docs | Svelte | 55.4 | Both are lists. Both have a list that can show content, and have room for content in a list. | — |
| [Ul · docs](../rhodist-pilot-bits-ui/docs-ul.md) | docs | Svelte | 55.4 | Both are lists. Both have a list that can show content, and have room for content in a list. | — |
| [Ul · naive-ui](naive-ui-ul.md) | naive-ui | Vue | 73.1 | Both are lists. Both have a list that can show content, and have room for content in a list. | — |
| [Legend](../vendor-chart-kit/vendor-chart-kit-legend.md) | @vendor/chart-kit | React | 73.9 | Both are lists. Both have a list that can show content. | Only this one has room for content in a list. |
| [List](naive-ui-list.md) | naive-ui | Vue | 71.4 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only List can appear only sometimes. |
| [NavigationMenuList](../rhodist-pilot-bits-ui/bits-ui-navigationmenulist.md) | bits-ui | Svelte | 64.2 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only NavigationMenuList can appear only sometimes, and has room for content. |
| [NzTimeline](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztimeline.md) | ng-zorro-antd | Angular | 70.5 | Both are lists. Both have a list that can show content. | Only this one has room for content in a list. Only NzTimeline can appear only sometimes, and has a list item in a list and room for content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
