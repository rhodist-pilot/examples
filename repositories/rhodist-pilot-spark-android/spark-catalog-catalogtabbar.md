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
rhodist version: source-28849daf2d67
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

- **Right-to-left layout.** Replace the 2 physical directional properties with logical equivalents (inline-start, inline-end), which follow text direction automatically. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (2 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, children. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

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
