---
name: NavigationMenuPopup
repository: mui/base-ui
source: navigation-menu/popup/NavigationMenuPopup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 80.25
findings:
  - component description
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NavigationMenuPopup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenuPopup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["NavigationMenuPopup"]{1.0000, 0.8000, 0.4286, 0.8572, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 15.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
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
    DismissibleNavigationDrawer: [0.45, 0.52]
    ModalNavigationDrawer: [0.45, 0.52]
    NavigationRail: [0.45, 0.63]
    PermanentNavigationDrawer: [0.45, 0.65]
    SparkDismissibleNavigationDrawer: [0.45, 0.42]
    SparkModalNavigationDrawer: [0.45, 0.42]
    SparkNavigationRail: [0.45, 0.54]
    SparkPermanentNavigationDrawer: [0.45, 0.50]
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

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
