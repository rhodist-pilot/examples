---
name: NavigationMenuPopup
repository: mui/base-ui
source: navigation-menu/popup/NavigationMenuPopup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 79.15
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NavigationMenuPopup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenuPopup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["NavigationMenuPopup"]{1.0000, 0.8000, 0.4286, 0.8572, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 15448 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `NavigationMenuPopup.mjs:20`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `NavigationMenuPopup.mjs:21`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `NavigationMenuPopup.mjs:22`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

## Similarity

```mermaid
quadrantChart
    title NavigationMenuPopup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationMenuPopup: [0.93, 0.50] radius: 8, color: #1a7f37
    DismissibleNavigationDrawer: [0.45, 0.54]
    ModalNavigationDrawer: [0.45, 0.54]
    NavigationRail: [0.45, 0.65]
    PermanentNavigationDrawer: [0.45, 0.66]
    SparkDismissibleNavigationDrawer: [0.45, 0.44]
    SparkModalNavigationDrawer: [0.45, 0.44]
    SparkNavigationRail: [0.45, 0.56]
    SparkPermanentNavigationDrawer: [0.45, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DismissibleNavigationDrawer](../rhodist-pilot-spark-android/spark-dismissiblenavigationdrawer.md) | spark | Jetpack Compose | 81.4 | Both are navigations. Both have a navigation that can show content. | Only this one has a navigation that can take focus. Only DismissibleNavigationDrawer has room for content in a navigation. |
| [ModalNavigationDrawer](../rhodist-pilot-spark-android/spark-modalnavigationdrawer.md) | spark | Jetpack Compose | 81.4 | Both are navigations. Both have a navigation that can show content. | Only this one has a navigation that can take focus. Only ModalNavigationDrawer has room for content in a navigation. |
| [NavigationRail](../rhodist-pilot-spark-android/spark-navigationrail.md) | spark | Jetpack Compose | 88.2 | Both are navigations. Both have a navigation that can show content. | Only this one has a navigation that can take focus. Only NavigationRail has room for content in a navigation. |
| [PermanentNavigationDrawer](../rhodist-pilot-spark-android/spark-permanentnavigationdrawer.md) | spark | Jetpack Compose | 89.0 | Both are navigations. Both have a navigation that can show content. | Only this one has a navigation that can take focus. Only PermanentNavigationDrawer has room for content in a navigation. |
| [SparkDismissibleNavigationDrawer](../rhodist-pilot-spark-android/spark-sparkdismissiblenavigationdrawer.md) | spark | Jetpack Compose | 75.5 | Both are navigations. Both have a navigation that can show content. | Only this one has a navigation that can take focus. Only SparkDismissibleNavigationDrawer has room for content in a navigation. |
| [SparkModalNavigationDrawer](../rhodist-pilot-spark-android/spark-sparkmodalnavigationdrawer.md) | spark | Jetpack Compose | 75.5 | Both are navigations. Both have a navigation that can show content. | Only this one has a navigation that can take focus. Only SparkModalNavigationDrawer has room for content in a navigation. |
| [SparkNavigationRail](../rhodist-pilot-spark-android/spark-sparknavigationrail.md) | spark | Jetpack Compose | 82.5 | Both are navigations. Both have a navigation that can show content. | Only this one has a navigation that can take focus. Only SparkNavigationRail has room for content in a navigation. |
| [SparkPermanentNavigationDrawer](../rhodist-pilot-spark-android/spark-sparkpermanentnavigationdrawer.md) | spark | Jetpack Compose | 80.5 | Both are navigations. Both have a navigation that can show content. | Only this one has a navigation that can take focus. Only SparkPermanentNavigationDrawer has room for content in a navigation. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
