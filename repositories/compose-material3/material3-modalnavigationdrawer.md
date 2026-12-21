---
name: ModalNavigationDrawer
repository: compose/material3
source: commonMain/androidx/compose/material3/NavigationDrawer.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 84.02
findings:
  - component description
  - few runtime dependencies
  - few todos
  - input naming
  - loading state handling
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ModalNavigationDrawer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ModalNavigationDrawer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ModalNavigationDrawer"]{1.0000, 1.0000, 0.8333, 0.5714, 0.5477, 0.7808, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **File size.** The component is 864 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: drawerContent (slot), content (slot). _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Scrim"] --> c["ModalNavigationDrawer"]
  p1["SideEffect"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ModalNavigationDrawer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ModalNavigationDrawer: [0.93, 0.50] radius: 8, color: #1a7f37
    Slider: [0.27, 0.49]
    Badge: [0.24, 0.42]
    CheckboxGroup: [0.24, 0.22]
    CommandGroupItems: [0.24, 0.17]
    CommandList: [0.24, 0.15]
    MenuCheckboxGroup: [0.24, 0.21]
    MenuGroup: [0.24, 0.17]
    NavigationMenu: [0.24, 0.31]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Slider](../rhodist-pilot-spark-web/spark-ui-components-slider.md) | @spark-ui/components | React | 83.2 | Both can carry a label and show content, and have room for content. | Not found in this one: what it is for. |
| [Badge](../rhodist-pilot-spark-web/spark-ui-components-badge.md) | @spark-ui/components | React | 78.9 | Both can carry a label and show content, and have room for content. | Only Badge can appear only sometimes. Not found in this one: what it is for. |
| [CheckboxGroup](../rhodist-pilot-bits-ui/bits-ui-checkboxgroup.md) | bits-ui | Svelte | 67.0 | Both can carry a label and show content, and have room for content. | Only CheckboxGroup can appear only sometimes. Not found in this one: what it is for. |
| [CommandGroupItems](../rhodist-pilot-bits-ui/bits-ui-commandgroupitems.md) | bits-ui | Svelte | 64.5 | Both can carry a label and show content, and have room for content. | Only CommandGroupItems can appear only sometimes. Not found in either: what it is for. |
| [CommandList](../rhodist-pilot-bits-ui/bits-ui-commandlist.md) | bits-ui | Svelte | 62.7 | Both can carry a label and show content, and have room for content. | Only CommandList can appear only sometimes. Not found in this one: what it is for. |
| [MenuCheckboxGroup](../rhodist-pilot-bits-ui/bits-ui-menucheckboxgroup.md) | bits-ui | Svelte | 66.7 | Both can carry a label and show content, and have room for content. | Only MenuCheckboxGroup can appear only sometimes. Not found in this one: what it is for. |
| [MenuGroup](../rhodist-pilot-bits-ui/bits-ui-menugroup.md) | bits-ui | Svelte | 64.5 | Both can carry a label and show content, and have room for content. | Only MenuGroup can appear only sometimes. Not found in this one: what it is for. |
| [NavigationMenu](../rhodist-pilot-bits-ui/bits-ui-navigationmenu.md) | bits-ui | Svelte | 72.4 | Both can carry a label and show content, and have room for content. | Only NavigationMenu can appear only sometimes. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
