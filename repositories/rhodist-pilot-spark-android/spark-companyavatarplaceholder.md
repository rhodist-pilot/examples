---
name: CompanyAvatarPlaceholder
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/image/AvatarCompany.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 79.64
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CompanyAvatarPlaceholder

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CompanyAvatarPlaceholder
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["CompanyAvatarPlaceholder"]{1.0000, 1.0000, 0.7500, 0.3750, 0.8600, 0.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: shape. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["CompanyAvatarPlaceholder"] --> u0["SparkAvatarCompany"]
```

**Components built on CompanyAvatarPlaceholder**

- [SparkAvatarCompany](spark-sparkavatarcompany.md)

## Similarity

```mermaid
quadrantChart
    title CompanyAvatarPlaceholder
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CompanyAvatarPlaceholder: [0.93, 0.50] radius: 8, color: #1a7f37
    ActiveIcon: [0.64, 0.29]
    AppIcon: [0.64, 0.03]
    AspectRatioDemo: [0.64, 0.27]
    Icon · material3: [0.64, 0.67]
    Icon · spark-core: [0.64, 0.38]
    Illustration: [0.64, 0.61]
    IllustrationContent · spark-catalog: [0.64, 0.03]
    IllustrationContent · spark-catalog: [0.64, 0.03]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [AppIcon](spark-catalog-appicon.md) | spark-catalog | Jetpack Compose | 48.8 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [AspectRatioDemo](../rhodist-pilot-bits-ui/docs-aspectratiodemo.md) | docs | Svelte | 66.0 | Both have an image that can show an image or media and carry a label. | Not found in either: what it is for. |
| [Icon · material3](../compose-material3/material3-commonmain-androidx-compose-material3-icon-icon.md) | material3 | Jetpack Compose | 90.1 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [Icon · spark-core](spark-core-icon.md) | spark-core | Jetpack Compose | 72.3 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [Illustration](spark-illustration.md) | spark | Jetpack Compose | 86.0 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [IllustrationContent · spark-catalog](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-illustrationcontent.md) | spark-catalog | Jetpack Compose | 50.1 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [IllustrationContent · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-illustrationcontent.md) | spark-catalog | Jetpack Compose | 50.1 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
