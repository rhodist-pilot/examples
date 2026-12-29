---
name: CatalogTabBar
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/tabbar/CatalogTabBar.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 50.58
findings:
  - component description
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - input documentation
  - rtl layout awareness
  - spacing tokens
  - test existence
  - theme compatibility
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CatalogTabBar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CatalogTabBar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["CatalogTabBar"]{0.2629, 1.0000, 0.3750, 0.0000, 0.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Right-to-left layout.** The layout has 2 styles fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 2 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["AppIcon"] --> c["CatalogTabBar"]
  c --> u0["HomeTabBar"]
```

**Components built on CatalogTabBar**

- [HomeTabBar](spark-catalog-hometabbar.md)

## Similarity

```mermaid
quadrantChart
    title CatalogTabBar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CatalogTabBar: [0.93, 0.50] radius: 8, color: #1a7f37
    SnackBarContent: [0.66, 0.97]
    DefaultRenderEmpty: [0.62, 0.87]
    Empty: [0.62, 0.97]
    SparkAvatarCompany: [0.62, 0.97]
    BadgedBoxIntentPreview: [0.61, 0.97]
    HomeTabBar: [0.61, 0.61]
    ActiveIcon: [0.60, 0.77]
    AppIcon: [0.60, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SnackBarContent](spark-snackbarcontent.md) | spark | Jetpack Compose | 79.5 | Both have an image that can show an image or media and carry a label, and have room for content. | Not found in either: what it is for. |
| [DefaultRenderEmpty](../rhodist-pilot-ant-design/antd-defaultrenderempty.md) | antd | React | 72.7 | Both have an image that can show an image or media and carry a label, and have room for content. | Only DefaultRenderEmpty can appear only sometimes. Not found in either: what it is for. |
| [Empty](../rhodist-pilot-ant-design/antd-components-empty-index-empty.md) | antd | React | 80.5 | Both have an image that can show an image or media and carry a label, and have room for content. | Only Empty can appear only sometimes. Not found in either: what it is for. |
| [SparkAvatarCompany](spark-sparkavatarcompany.md) | spark | Jetpack Compose | 81.4 | Both have an image that can show an image or media and carry a label, and have room for content. | Only SparkAvatarCompany can appear only sometimes. Not found in either: what it is for. |
| [BadgedBoxIntentPreview](spark-badgedboxintentpreview.md) | spark | Jetpack Compose | 80.4 | Both have an image that can show an image or media and carry a label, and have room for content. | Only BadgedBoxIntentPreview has text. Not found in either: what it is for. |
| [HomeTabBar](spark-catalog-hometabbar.md) | spark-catalog | Jetpack Compose | 57.0 | Both can show content, and have an image that can show an image or media and carry a label. | Only this one has room for content. Not found in either: what it is for. |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both have an image that can show an image or media and carry a label. | Only this one can show content, and has room for content. Not found in this one: what it is for. |
| [AppIcon](spark-catalog-appicon.md) | spark-catalog | Jetpack Compose | 48.8 | Both have an image that can show an image or media and carry a label. | Only this one can show content, and has room for content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
