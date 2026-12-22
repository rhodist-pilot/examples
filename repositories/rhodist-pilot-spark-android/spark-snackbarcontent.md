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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: icon, backgroundColor, modifier, title, onDismissClick, content. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Design Token Compliance

- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **File size.** The component is 651 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
