---
name: PermanentNavigationDrawer
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/navigation/PermanentNavigationDrawer.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 89.03
findings:
  - edge case coverage
  - few runtime dependencies
  - input naming
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - DismissibleNavigationDrawer
  - ModalNavigationDrawer
  - NavigationRail
  - SparkDismissibleNavigationDrawer
  - SparkModalNavigationDrawer
  - SparkNavigationRail
  - SparkPermanentNavigationDrawer
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# PermanentNavigationDrawer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PermanentNavigationDrawer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["PermanentNavigationDrawer"]{1.0000, 0.8333, 0.8125, 0.8600, 0.3334, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: drawerContent (slot), content (slot). _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkPermanentNavigationDrawer"] --> c["PermanentNavigationDrawer"]
```

## Similarity

```mermaid
quadrantChart
    title PermanentNavigationDrawer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PermanentNavigationDrawer: [0.93, 0.50] radius: 8, color: #1a7f37
    DismissibleNavigationDrawer: [0.78, 0.37]
    ModalNavigationDrawer: [0.78, 0.37]
    NavigationRail: [0.78, 0.49]
    SparkDismissibleNavigationDrawer: [0.78, 0.27]
    SparkModalNavigationDrawer: [0.78, 0.27]
    SparkNavigationRail: [0.78, 0.39]
    SparkPermanentNavigationDrawer: [0.78, 0.36]
    NavigationMenu: [0.49, 0.22]
```

The most similar is DismissibleNavigationDrawer. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) | spark | Jetpack Compose | 81.4 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | — |
| [ModalNavigationDrawer](spark-modalnavigationdrawer.md) | spark | Jetpack Compose | 81.4 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | — |
| [NavigationRail](spark-navigationrail.md) | spark | Jetpack Compose | 88.2 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | — |
| [SparkDismissibleNavigationDrawer](spark-sparkdismissiblenavigationdrawer.md) | spark | Jetpack Compose | 75.5 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | — |
| [SparkModalNavigationDrawer](spark-sparkmodalnavigationdrawer.md) | spark | Jetpack Compose | 75.5 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | — |
| [SparkNavigationRail](spark-sparknavigationrail.md) | spark | Jetpack Compose | 82.5 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | — |
| [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) | spark | Jetpack Compose | 80.5 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | — |
| [NavigationMenu](../rhodist-pilot-bits-ui/bits-ui-navigationmenu.md) | bits-ui | Svelte | 72.4 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | Only NavigationMenu can appear only sometimes, has a navigation that can carry a label, and has room for content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
