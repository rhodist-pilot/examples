---
name: IconButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/image/AvatarAddonScope.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 81.64
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - semantic elements
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# IconButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title IconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["IconButton"]{0.8421, 1.0000, 1.0000, 0.3750, 0.8923, 0.0000, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onClick, modifier, icon. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title IconButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    IconButton: [0.93, 0.50] radius: 8, color: #1a7f37
    UpNavigationIcon: [0.55, 0.47]
    DismissIcon: [0.52, 0.38]
    SparkSelectTrailingIcon: [0.52, 0.47]
    ActiveIcon: [0.48, 0.26]
    AppIcon: [0.48, 0.03]
    AspectRatioDemo: [0.48, 0.24]
    CompanyAvatarPlaceholder: [0.48, 0.47]
    Icon: [0.48, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [UpNavigationIcon](spark-upnavigationicon.md) | spark | Jetpack Compose | 80.0 | Both can be pressed, and have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [DismissIcon](spark-dismissicon.md) | spark | Jetpack Compose | 74.7 | Both can be pressed, and have an image that can show an image or media and carry a label. | Only DismissIcon can show content, and has text in a tooltip. Not found in either: what it is for. |
| [SparkSelectTrailingIcon](spark-sparkselecttrailingicon.md) | spark | Jetpack Compose | 79.8 | Both can be pressed, and have an image that can show an image or media and carry a label. | Only SparkSelectTrailingIcon can appear only sometimes. Not found in this one: what it is for. |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both have an image that can show an image or media and carry a label. | Only this one can be pressed. Not found in this one: what it is for. |
| [AppIcon](spark-catalog-appicon.md) | spark-catalog | Jetpack Compose | 48.8 | Both have an image that can show an image or media and carry a label. | Only this one can be pressed. Not found in this one: what it is for. |
| [AspectRatioDemo](../rhodist-pilot-bits-ui/docs-aspectratiodemo.md) | docs | Svelte | 66.0 | Both have an image that can show an image or media and carry a label. | Only this one can be pressed. Not found in either: what it is for. |
| [CompanyAvatarPlaceholder](spark-companyavatarplaceholder.md) | spark | Jetpack Compose | 79.6 | Both have an image that can show an image or media and carry a label. | Only this one can be pressed. Not found in either: what it is for. |
| [Icon](../compose-material3/material3-commonmain-androidx-compose-material3-icon-icon.md) | material3 | Jetpack Compose | 90.1 | Both have an image that can show an image or media and carry a label. | Only this one can be pressed. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
