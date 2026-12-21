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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, containerColor, contentColor, header, windowInsets, content. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 2 found. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: header (slot), content (slot). _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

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
