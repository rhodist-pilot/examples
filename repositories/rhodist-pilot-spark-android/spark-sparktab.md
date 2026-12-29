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
rhodist version: source-104857db1256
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: trailingContent (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **File size.** The component is 673 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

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
