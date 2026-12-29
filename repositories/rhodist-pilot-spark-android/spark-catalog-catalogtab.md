---
name: CatalogTab
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/tabbar/CatalogTabBar.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 61.75
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few hardcoded values
  - few runtime dependencies
  - input documentation
  - rtl layout awareness
  - spacing tokens
  - style overrides
  - test existence
  - text overflow handling
  - theme compatibility
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CatalogTab

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CatalogTab
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["CatalogTab"]{1.0000, 0.6169, 0.7500, 0.3750, 0.0000, 0.0000, 1.0000, 1.0000, 0.5714, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: selected, onTabSelected, index, title. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Right-to-left layout.** The layout has 2 styles fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 6 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title CatalogTab
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CatalogTab: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkTab: [0.60, 0.92]
    Tab · material3: [0.59, 0.89]
    Tab · spark: [0.58, 0.96]
    NavigationRailItem: [0.48, 0.95]
    SparkNavigationRailItem: [0.48, 0.86]
    TabsTab: [0.47, 0.87]
    Tabs.Trigger: [0.46, 0.87]
    Tab · acme/react: [0.46, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkTab](spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both are tabs. Both have a tab that can be pressed and be selected. | Only this one has text in a tab. Only SparkTab can show content, has a tab that can be disabled, and has room for content in a tab. |
| [Tab · material3](../compose-material3/material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both are tabs. Both have a tab that can be pressed and be selected. | Only this one has text in a tab. Only Tab · material3 can appear only sometimes, has a tab that can be disabled, and has room for content in a tab. |
| [Tab · spark](spark-tab.md) | spark | Jetpack Compose | 89.1 | Both are tabs. Both have a tab that can be pressed and be selected. | Only this one has text in a tab. Only Tab · spark can show content, has a tab that can be disabled, and has room for content in a tab. |
| [NavigationRailItem](spark-navigationrailitem.md) | spark | Jetpack Compose | 88.5 | Both are tabs. Both have a tab that can be pressed and be selected. | Only this one has text in a tab. Only NavigationRailItem has a tab that can be disabled, and has an image that can show an image or media and carry a label. |
| [SparkNavigationRailItem](spark-sparknavigationrailitem.md) | spark | Jetpack Compose | 83.6 | Both are tabs. Both have a tab that can be pressed and be selected. | Only this one has text in a tab. Only SparkNavigationRailItem has a tab that can be disabled, and has an image that can show an image or media and carry a label. |
| [TabsTab](../mui-base-ui/base-ui-react-tabstab.md) | @base-ui/react | React | 83.7 | Both are tabs. Both have a tab that can be pressed and be selected. | Only this one has text in a tab. Only TabsTab has a tab that can react to focus, show content and control another part. |
| [Tabs.Trigger](../rhodist-pilot-spark-web/spark-ui-components-tabs-trigger.md) | @spark-ui/components | React | 83.8 | Both are tabs. Both have a tab that can be pressed and be selected. | Only this one has text in a tab. Only Tabs.Trigger has a tab that can react to focus, show content and control another part. |
| [Tab · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tab.md) | @acme/react | React | 62.0 | Both are tabs. Both have a tab that can be pressed and be selected. | Only this one has text in a tab. Only Tab · @acme/react has a tab that can take focus, show content and control another part. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
