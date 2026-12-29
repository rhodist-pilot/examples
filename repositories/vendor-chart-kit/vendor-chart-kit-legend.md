---
name: Legend
repository: vendor/chart-kit
source: dist/index.js
framework: React
written or installed: installed
owner: none
score: 73.9
findings:
  - component description
  - import hygiene
  - input documentation
  - input naming
  - null tolerance
  - style overrides
very similar components: none
component version: 3.0.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Legend

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Legend
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Legend"]{1.0000, 0.8000, 0.0000, 1.0000, 0.9167, 1.0000, 1.0000, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: items. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: items (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Legend
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Legend: [0.93, 0.50] radius: 8, color: #1a7f37
    Dropdown.Items: [0.71, 0.55]
    Ol · docs: [0.71, 0.19]
    Ol · naive-ui: [0.71, 0.49]
    Ul · docs: [0.71, 0.19]
    Ul · naive-ui: [0.71, 0.49]
    List: [0.65, 0.46]
    NavigationMenuList: [0.63, 0.34]
    NzTimeline: [0.62, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Dropdown.Items](../rhodist-pilot-spark-web/spark-ui-components-dropdown-items.md) | @spark-ui/components | React | 76.7 | Both are lists. Both have a list that can show content. | Only Dropdown.Items has room for content in a list. |
| [Ol · docs](../rhodist-pilot-bits-ui/docs-ol.md) | docs | Svelte | 55.4 | Both are lists. Both have a list that can show content. | Only Ol · docs has room for content in a list. |
| [Ol · naive-ui](../rhodist-pilot-naive-ui/naive-ui-ol.md) | naive-ui | Vue | 73.1 | Both are lists. Both have a list that can show content. | Only Ol · naive-ui has room for content in a list. |
| [Ul · docs](../rhodist-pilot-bits-ui/docs-ul.md) | docs | Svelte | 55.4 | Both are lists. Both have a list that can show content. | Only Ul · docs has room for content in a list. |
| [Ul · naive-ui](../rhodist-pilot-naive-ui/naive-ui-ul.md) | naive-ui | Vue | 73.1 | Both are lists. Both have a list that can show content. | Only Ul · naive-ui has room for content in a list. |
| [List](../rhodist-pilot-naive-ui/naive-ui-list.md) | naive-ui | Vue | 71.4 | Both are lists. Both have a list that can show content. | Only List can appear only sometimes, and has room for content in a list. |
| [NavigationMenuList](../rhodist-pilot-bits-ui/bits-ui-navigationmenulist.md) | bits-ui | Svelte | 64.2 | Both are lists. Both have a list that can show content. | Only NavigationMenuList can appear only sometimes, and has room for content in a list and room for content. |
| [NzTimeline](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztimeline.md) | ng-zorro-antd | Angular | 68.6 | Both are lists. Both have a list that can show content. | Only NzTimeline can appear only sometimes, and has a list item in a list and room for content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
