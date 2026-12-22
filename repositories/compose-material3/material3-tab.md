---
name: Tab
repository: compose/material3
source: commonMain/androidx/compose/material3/Tab.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 85.33
findings:
  - component description
  - controlled uncontrolled support
  - few runtime dependencies
  - few todos
  - input defaults
  - input naming
  - simple functions
  - small files
  - tree shakability
very similar components:
  - SparkTab
  - Tab · spark
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Tab

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tab
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Tab"]{1.0000, 1.0000, 0.7667, 0.5714, 0.5477, 0.6250, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 5 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 1190 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 20. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: text (slot), icon (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["TabBaselineLayout"] --> c["Tab"]
```

## Similarity

```mermaid
quadrantChart
    title Tab
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tab · material3: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkTab: [0.86, 0.53]
    Tab · spark: [0.83, 0.56]
    NavigationRailItem: [0.61, 0.55]
    SparkNavigationRailItem: [0.61, 0.47]
    WaTab: [0.61, 0.34]
    CatalogTab: [0.59, 0.11]
    TabsTrigger: [0.51, 0.27]
    Tab · headlessui/vue: [0.50, 0.49]
```

The most similar is SparkTab. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkTab](../rhodist-pilot-spark-android/spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected, and have room for content in a tab. | Only this one can appear only sometimes. |
| [Tab · spark](../rhodist-pilot-spark-android/spark-tab.md) | spark | Jetpack Compose | 89.1 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected, and have room for content in a tab. | Only this one can appear only sometimes. |
| [NavigationRailItem](../rhodist-pilot-spark-android/spark-navigationrailitem.md) | spark | Jetpack Compose | 88.5 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one can appear only sometimes and show content, and has room for content in a tab. Only NavigationRailItem has an image that can show an image or media and carry a label, and has an image in a tab. |
| [SparkNavigationRailItem](../rhodist-pilot-spark-android/spark-sparknavigationrailitem.md) | spark | Jetpack Compose | 83.6 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one can appear only sometimes and show content, and has room for content in a tab. Only SparkNavigationRailItem has an image that can show an image or media and carry a label, and has an image in a tab. |
| [WaTab](../rhodist-pilot-webawesome/awesome-me-webawesome-watab.md) | @awesome.me/webawesome | Lit | 75.8 | Both are tabs. Both have a tab that can be disabled and be selected, and have room for content in a tab. | Only this one can appear only sometimes, and has a tab that can be pressed. Only WaTab has a tab that can take focus. |
| [CatalogTab](../rhodist-pilot-spark-android/spark-catalog-catalogtab.md) | spark-catalog | Jetpack Compose | 61.8 | Both are tabs. Both have a tab that can be pressed and be selected. | Only this one can appear only sometimes, has a tab that can be disabled, and has room for content in a tab. Only CatalogTab has text in a tab. |
| [TabsTrigger](../rhodist-pilot-bits-ui/bits-ui-tabstrigger.md) | bits-ui | Svelte | 71.7 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected, and have room for content in a tab. | Only TabsTrigger has a tab that can react to focus, respond to keys and take focus. |
| [Tab · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tab.md) | @headlessui/vue | Vue | 84.9 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one can appear only sometimes, and has room for content in a tab. Only Tab · @headlessui/vue has a tab that can respond to keys, take focus and show content. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
