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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: selected, onClick, icon, modifier, enabled, label, alwaysShowLabel, colors, interactionSource. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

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
