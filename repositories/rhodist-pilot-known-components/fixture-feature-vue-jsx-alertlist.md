---
name: AlertList
repository: rhodist-pilot/known-components
source: feature-vue-jsx/src/Alert/Alert.tsx
framework: Vue
written or installed: written
owner: none
score: 88.53
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - usage examples
  - visual regression baseline
very similar components: none
component version: 2.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# AlertList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AlertList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["AlertList"]{1.0000, 1.0000, 1.0000, 0.6875, 0.4000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `Alert.tsx:108`: The `ul` element has an implicit role of `list`. Defining this explicitly is redundant and should be avoided.

## Similarity

```mermaid
quadrantChart
    title AlertList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AlertList: [0.93, 0.50] radius: 8, color: #1a7f37
    WaTimeline: [0.56, 0.28]
    Combobox.Items: [0.40, 0.35]
    List: [0.39, 0.21]
    NavigationMenuList: [0.38, 0.10]
    Dropdown.Items: [0.37, 0.30]
    Ol · docs: [0.37, 0.03]
    Ol · naive-ui: [0.37, 0.24]
    Ul: [0.37, 0.03]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaTimeline](../rhodist-pilot-webawesome/awesome-me-webawesome-watimeline.md) | @awesome.me/webawesome | Lit | 75.1 | Both are lists. Both have a list that can carry a label and show content, and have room for content in a list. | Only this one can appear only sometimes, and has text that can show that it is busy. |
| [Combobox.Items](../rhodist-pilot-spark-web/spark-ui-components-combobox-items.md) | @spark-ui/components | React | 79.6 | Both are lists. Both can show that it is busy and appear only sometimes, have a list that can show content, and have room for content in a list. | Only this one has text that can show that it is busy, and has a list that can carry a label. Only Combobox.Items has a list that can show that it is busy, has text that can show content, and has a status in a list. |
| [List](../rhodist-pilot-naive-ui/naive-ui-list.md) | naive-ui | Vue | 71.4 | Both are lists. Both can appear only sometimes, have a list that can show content, and have room for content in a list. | Only this one has text that can show that it is busy, and has a list that can carry a label. |
| [NavigationMenuList](../rhodist-pilot-bits-ui/bits-ui-navigationmenulist.md) | bits-ui | Svelte | 64.2 | Both are lists. Both can appear only sometimes, have a list that can show content, and have room for content in a list. | Only this one has text that can show that it is busy, and has a list that can carry a label. Only NavigationMenuList has room for content. |
| [Dropdown.Items](../rhodist-pilot-spark-web/spark-ui-components-dropdown-items.md) | @spark-ui/components | React | 76.7 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only this one can appear only sometimes, has text that can show that it is busy, and has a list that can carry a label. |
| [Ol · docs](../rhodist-pilot-bits-ui/docs-ol.md) | docs | Svelte | 55.4 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only this one can appear only sometimes, has text that can show that it is busy, and has a list that can carry a label. |
| [Ol · naive-ui](../rhodist-pilot-naive-ui/naive-ui-ol.md) | naive-ui | Vue | 73.1 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only this one can appear only sometimes, has text that can show that it is busy, and has a list that can carry a label. |
| [Ul](../rhodist-pilot-bits-ui/docs-ul.md) | docs | Svelte | 55.4 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only this one can appear only sometimes, has text that can show that it is busy, and has a list that can carry a label. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
