---
name: SparkNavigationRail
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationRail.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 82.54
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - input naming
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - DismissibleNavigationDrawer
  - ModalNavigationDrawer
  - NavigationRail
  - PermanentNavigationDrawer
  - SparkDismissibleNavigationDrawer
  - SparkModalNavigationDrawer
  - SparkPermanentNavigationDrawer
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkNavigationRail

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkNavigationRail
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SparkNavigationRail"]{1.0000, 0.8333, 0.4375, 0.8600, 0.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, containerColor, contentColor, header, windowInsets, content. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 2 usage examples. Add examples of common uses. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: header (slot), content (slot). Rename them to match. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkNavigationRail"] --> u0["NavigationRail"]
```

**Components built on SparkNavigationRail**

- [NavigationRail](spark-navigationrail.md)

## Similarity

```mermaid
quadrantChart
    title SparkNavigationRail
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkNavigationRail: [0.93, 0.50] radius: 8, color: #1a7f37
    DismissibleNavigationDrawer: [0.78, 0.48]
    ModalNavigationDrawer: [0.78, 0.48]
    NavigationRail: [0.78, 0.59]
    PermanentNavigationDrawer: [0.78, 0.61]
    SparkDismissibleNavigationDrawer: [0.78, 0.38]
    SparkModalNavigationDrawer: [0.78, 0.38]
    SparkPermanentNavigationDrawer: [0.78, 0.47]
    NavigationMenu: [0.49, 0.33]
```

The most similar is DismissibleNavigationDrawer. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) | spark | Jetpack Compose | 81.4 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | — |
| [ModalNavigationDrawer](spark-modalnavigationdrawer.md) | spark | Jetpack Compose | 81.4 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | — |
| [NavigationRail](spark-navigationrail.md) | spark | Jetpack Compose | 88.2 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | — |
| [PermanentNavigationDrawer](spark-permanentnavigationdrawer.md) | spark | Jetpack Compose | 89.0 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | — |
| [SparkDismissibleNavigationDrawer](spark-sparkdismissiblenavigationdrawer.md) | spark | Jetpack Compose | 75.5 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | — |
| [SparkModalNavigationDrawer](spark-sparkmodalnavigationdrawer.md) | spark | Jetpack Compose | 75.5 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | — |
| [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) | spark | Jetpack Compose | 80.5 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | — |
| [NavigationMenu](../rhodist-pilot-bits-ui/bits-ui-navigationmenu.md) | bits-ui | Svelte | 72.4 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | Only NavigationMenu can appear only sometimes, has a navigation that can carry a label, and has room for content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
