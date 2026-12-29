---
name: Tab
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/tab/Tab.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 89.14
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input naming
  - small files
  - tree shakability
  - usage guidance
  - visual regression baseline
very similar components:
  - SparkTab
  - Tab · material3
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Tab

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tab
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Tab"]{1.0000, 1.0000, 0.7531, 0.7500, 0.8923, 0.3334, 0.8964, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: trailingContent (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **File size.** The component is 673 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkTab"] --> c["Tab"]
```

## Similarity

```mermaid
quadrantChart
    title Tab
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tab · spark: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkTab: [0.85, 0.46]
    Tab · material3: [0.83, 0.44]
    NavigationRailItem: [0.61, 0.49]
    SparkNavigationRailItem: [0.61, 0.41]
    WaTab: [0.60, 0.28]
    CatalogTab: [0.58, 0.04]
    Tab · headlessui/vue: [0.53, 0.43]
    Tab · acme/react: [0.52, 0.05]
```

The most similar is SparkTab. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkTab](spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected, and have room for content in a tab. | — |
| [Tab · material3](../compose-material3/material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected, and have room for content in a tab. | Only Tab · material3 can appear only sometimes. |
| [NavigationRailItem](spark-navigationrailitem.md) | spark | Jetpack Compose | 88.5 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one can show content, and has room for content in a tab. Only NavigationRailItem has an image that can show an image or media and carry a label, and has an image in a tab. |
| [SparkNavigationRailItem](spark-sparknavigationrailitem.md) | spark | Jetpack Compose | 83.6 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one can show content, and has room for content in a tab. Only SparkNavigationRailItem has an image that can show an image or media and carry a label, and has an image in a tab. |
| [WaTab](../rhodist-pilot-webawesome/awesome-me-webawesome-watab.md) | @awesome.me/webawesome | Lit | 75.8 | Both are tabs. Both have a tab that can be disabled and be selected, and have room for content in a tab. | Only this one has a tab that can be pressed. Only WaTab has a tab that can take focus. |
| [CatalogTab](spark-catalog-catalogtab.md) | spark-catalog | Jetpack Compose | 61.8 | Both are tabs. Both have a tab that can be pressed and be selected. | Only this one can show content, has a tab that can be disabled, and has room for content in a tab. Only CatalogTab has text in a tab. |
| [Tab · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tab.md) | @headlessui/vue | Vue | 84.9 | Both are tabs. Both have a tab that can be disabled, be pressed and be selected. | Only this one has room for content in a tab. Only Tab · @headlessui/vue has a tab that can respond to keys, take focus and control another part. |
| [Tab · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tab.md) | @acme/react | React | 62.0 | Both are tabs. Both have a tab that can be pressed and be selected, and have room for content in a tab. | Only this one has a tab that can be disabled. Only Tab · @acme/react has a tab that can take focus and control another part. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
