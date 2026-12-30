---
name: SnackBarContent
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/snackbars/Snackbar.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 79.55
findings:
  - component description
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - small files
  - spacing tokens
  - theme compatibility
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SnackBarContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SnackBarContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SnackBarContent"]{1.0000, 0.5600, 0.8333, 0.5000, 0.8923, 0.0000, 0.9025, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: icon, backgroundColor, modifier, title, onDismissClick, content. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Design Token Compliance

- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **File size.** The component is 651 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ProvideTextStyle"] --> c["SnackBarContent"]
  c --> u0["SparkSnackbar"]
```

**Components built on SnackBarContent**

- [SparkSnackbar](spark-sparksnackbar.md)

## Similarity

```mermaid
quadrantChart
    title SnackBarContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SnackBarContent: [0.93, 0.50] radius: 8, color: #1a7f37
    CatalogTabBar: [0.66, 0.03]
    DefaultRenderEmpty: [0.62, 0.39]
    Empty: [0.62, 0.52]
    SparkAvatarCompany: [0.62, 0.53]
    BadgedBoxIntentPreview: [0.61, 0.51]
    HomeTabBar: [0.61, 0.12]
    ActiveIcon: [0.60, 0.29]
    AppIcon: [0.60, 0.03]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CatalogTabBar](spark-catalog-catalogtabbar.md) | spark-catalog | Jetpack Compose | 50.6 | Both have an image that can show an image or media and carry a label, and have room for content. | Not found in either: what it is for. |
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
