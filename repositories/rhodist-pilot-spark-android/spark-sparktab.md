---
name: SparkTab
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/tab/Tab.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 86.92
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input naming
  - small files
  - usage guidance
  - visual regression baseline
very similar components:
  - Tab · material3
  - Tab · spark
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SparkTab

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkTab
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkTab"]{1.0000, 1.0000, 0.7458, 0.7500, 0.8923, 0.0000, 0.8964, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: trailingContent (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 12 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **File size.** The component is 673 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CompositionLocalProvider"] --> c["SparkTab"]
  c --> u0["Tab"]
```

**Components built on SparkTab**

- [Tab](spark-tab.md)

## Similarity

```mermaid
quadrantChart
    title SparkTab
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkTab: [0.93, 0.50] radius: 8, color: #1a7f37
    Tab · material3: [0.86, 0.47]
    Tab · spark: [0.85, 0.54]
    NavigationRailItem: [0.63, 0.53]
    SparkNavigationRailItem: [0.63, 0.44]
    WaTab: [0.62, 0.31]
    CatalogTab: [0.60, 0.08]
    Tab · headlessui/vue: [0.51, 0.47]
    Tab · acme/react: [0.50, 0.08]
```

The most similar is Tab · material3. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Tab · material3](../compose-material3/material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected, and have room for content in a tab. | Only Tab · material3 can appear only sometimes. |
| [Tab · spark](spark-tab.md) | spark | Jetpack Compose | 89.1 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected, and have room for content in a tab. | — |
| [NavigationRailItem](spark-navigationrailitem.md) | spark | Jetpack Compose | 88.5 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one can show content, and has room for content in a tab. Only NavigationRailItem has an image that can show an image or media and carry a label, and has an image in a tab. |
| [SparkNavigationRailItem](spark-sparknavigationrailitem.md) | spark | Jetpack Compose | 83.6 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one can show content, and has room for content in a tab. Only SparkNavigationRailItem has an image that can show an image or media and carry a label, and has an image in a tab. |
| [WaTab](../rhodist-pilot-webawesome/awesome-me-webawesome-watab.md) | @awesome.me/webawesome | Lit | 75.8 | Both are tabs. Both have a tab that can be disabled and be selected, and have room for content in a tab. | Only this one has a tab that can be pressed. Only WaTab has a tab that can take focus. |
| [CatalogTab](spark-catalog-catalogtab.md) | spark-catalog | Jetpack Compose | 61.8 | Both are tabs. Both have a tab that can be pressed and be selected. | Only this one can show content, has a tab that can be disabled, and has room for content in a tab. Only CatalogTab has text in a tab. |
| [Tab · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tab.md) | @headlessui/vue | Vue | 84.9 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one has room for content in a tab. Only Tab · @headlessui/vue has a tab that can respond to keys, take focus and show content. |
| [Tab · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tab.md) | @acme/react | React | 62.0 | Both are tabs. Both have a tab that can be pressed and be selected, and have room for content in a tab. | Only this one has a tab that can be disabled. Only Tab · @acme/react has a tab that can take focus, show content and control another part. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
