---
name: SparkNavigationRailItem
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationRailItem.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 83.6
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - NavigationRailItem
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkNavigationRailItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkNavigationRailItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkNavigationRailItem"]{1.0000, 1.0000, 0.8542, 0.3750, 0.8923, 0.0000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: selected, onClick, icon, modifier, enabled, label, alwaysShowLabel, colors, interactionSource. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkNavigationRailItem"] --> u0["NavigationRailItem"]
```

**Components built on SparkNavigationRailItem**

- [NavigationRailItem](spark-navigationrailitem.md)

## Similarity

```mermaid
quadrantChart
    title SparkNavigationRailItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkNavigationRailItem: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationRailItem: [0.89, 0.58]
    SparkTab: [0.63, 0.56]
    Tab · material3: [0.61, 0.53]
    Tab · spark: [0.61, 0.59]
    CatalogTab: [0.48, 0.14]
    WaTab: [0.46, 0.37]
    Tab · headlessui/vue: [0.46, 0.52]
    TabsTrigger: [0.40, 0.30]
```

The most similar is NavigationRailItem. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavigationRailItem](spark-navigationrailitem.md) | spark | Jetpack Compose | 88.5 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected, and have an image that can show an image or media. | — |
| [SparkTab](spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one has an image that can show an image or media and carry a label, and has an image in a tab. Only SparkTab can show content, and has room for content in a tab. |
| [Tab · material3](../compose-material3/material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one has an image that can show an image or media and carry a label, and has an image in a tab. Only Tab · material3 can appear only sometimes and show content, and has room for content in a tab. |
| [Tab · spark](spark-tab.md) | spark | Jetpack Compose | 89.1 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one has an image that can show an image or media and carry a label, and has an image in a tab. Only Tab · spark can show content, and has room for content in a tab. |
| [CatalogTab](spark-catalog-catalogtab.md) | spark-catalog | Jetpack Compose | 61.8 | Both are tabs. Both have a tab that can be pressed and be selected. | Only this one has a tab that can be disabled, and has an image that can show an image or media and carry a label. Only CatalogTab has text in a tab. |
| [WaTab](../rhodist-pilot-webawesome/awesome-me-webawesome-watab.md) | @awesome.me/webawesome | Lit | 75.8 | Both are tabs. Both have a tab that can be disabled and be selected. | Only this one has a tab that can be pressed, and has an image that can show an image or media and carry a label. Only WaTab can show content, has a tab that can take focus, and has room for content in a tab. |
| [Tab · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tab.md) | @headlessui/vue | Vue | 84.9 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one has an image that can show an image or media and carry a label, and has an image in a tab. Only Tab · @headlessui/vue has a tab that can respond to keys, take focus and show content. |
| [TabsTrigger](../rhodist-pilot-bits-ui/bits-ui-tabstrigger.md) | bits-ui | Svelte | 71.7 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one has an image that can show an image or media and carry a label, and has an image in a tab. Only TabsTrigger has a tab that can react to focus, respond to keys and take focus. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
