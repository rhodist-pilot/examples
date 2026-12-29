---
name: AppIcon
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/tabbar/CatalogTabBar.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 48.75
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few hardcoded values
  - few runtime dependencies
  - spacing tokens
  - style overrides
  - test existence
  - theme compatibility
  - usage examples
  - usage guidance
very similar components:
  - ActiveIcon
  - Icon · material3
  - Icon · spark-core
  - Illustration
  - IllustrationContent · spark-catalog
  - IllustrationContent · spark-catalog
  - Img
  - NzImageView
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# AppIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AppIcon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["AppIcon"]{0.2743, 0.5000, 0.5000, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Illustration"] --> c["AppIcon"]
  c --> u0["CatalogTabBar"]
```

**Components built on AppIcon**

- [CatalogTabBar](spark-catalog-catalogtabbar.md)

## Similarity

```mermaid
quadrantChart
    title AppIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AppIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    ActiveIcon: [0.80, 0.80]
    Icon · material3: [0.80, 0.97]
    Icon · spark-core: [0.80, 0.89]
    Illustration: [0.80, 0.97]
    IllustrationContent · spark-catalog: [0.80, 0.52]
    IllustrationContent · spark-catalog: [0.80, 0.52]
    Img: [0.80, 0.67]
    NzImageView: [0.80, 0.97]
```

The most similar is ActiveIcon. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [Icon · material3](../compose-material3/material3-commonmain-androidx-compose-material3-icon-icon.md) | material3 | Jetpack Compose | 90.1 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [Icon · spark-core](spark-core-icon.md) | spark-core | Jetpack Compose | 72.3 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [Illustration](spark-illustration.md) | spark | Jetpack Compose | 86.0 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [IllustrationContent · spark-catalog](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-illustrationcontent.md) | spark-catalog | Jetpack Compose | 50.1 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [IllustrationContent · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-illustrationcontent.md) | spark-catalog | Jetpack Compose | 50.1 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [Img](../rhodist-pilot-bits-ui/docs-img.md) | docs | Svelte | 59.0 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [NzImageView](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzimageview.md) | ng-zorro-antd | Angular | 77.8 | Both are images. Both have an image that can show an image or media and carry a label. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
