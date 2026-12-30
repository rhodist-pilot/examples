---
name: HomeTabBar
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/CatalogApp.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 56.98
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - error containment
  - few runtime dependencies
  - input documentation
  - loading state handling
  - no dead code
  - small files
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# HomeTabBar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title HomeTabBar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["HomeTabBar"]{1.0000, 0.9286, 0.0714, 0.0000, 0.0000, 0.9620, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: tabSelected, onTabSelected, modifier. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Code Quality

- **Unused code.** The component contains 1 piece of code that can never run or that nothing uses. Remove it. _Effort: small._
- **File size.** The component is 317 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CatalogTabBar"] --> c["HomeTabBar"]
  p1["CatalogTabs"] --> c
```

## Similarity

```mermaid
quadrantChart
    title HomeTabBar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    HomeTabBar: [0.93, 0.50] radius: 8, color: #1a7f37
    ActiveIcon: [0.64, 0.67]
    AppIcon: [0.64, 0.36]
    AspectRatioDemo: [0.64, 0.65]
    CompanyAvatarPlaceholder: [0.64, 0.88]
    Icon · material3: [0.64, 0.97]
    Icon · spark-core: [0.64, 0.76]
    Illustration: [0.64, 0.97]
    IllustrationContent: [0.64, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both have an image that can show an image or media and carry a label. | Only this one can show content. Not found in this one: what it is for. |
| [AppIcon](spark-catalog-appicon.md) | spark-catalog | Jetpack Compose | 48.8 | Both have an image that can show an image or media and carry a label. | Only this one can show content. Not found in this one: what it is for. |
| [AspectRatioDemo](../rhodist-pilot-bits-ui/docs-aspectratiodemo.md) | docs | Svelte | 66.0 | Both have an image that can show an image or media and carry a label. | Only this one can show content. Not found in either: what it is for. |
| [CompanyAvatarPlaceholder](spark-companyavatarplaceholder.md) | spark | Jetpack Compose | 79.6 | Both have an image that can show an image or media and carry a label. | Only this one can show content. Not found in either: what it is for. |
| [Icon · material3](../compose-material3/material3-commonmain-androidx-compose-material3-icon-icon.md) | material3 | Jetpack Compose | 90.1 | Both have an image that can show an image or media and carry a label. | Only this one can show content. Not found in this one: what it is for. |
| [Icon · spark-core](spark-core-icon.md) | spark-core | Jetpack Compose | 72.3 | Both have an image that can show an image or media and carry a label. | Only this one can show content. Not found in this one: what it is for. |
| [Illustration](spark-illustration.md) | spark | Jetpack Compose | 86.0 | Both have an image that can show an image or media and carry a label. | Only this one can show content. Not found in this one: what it is for. |
| [IllustrationContent](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-illustrationcontent.md) | spark-catalog | Jetpack Compose | 50.1 | Both have an image that can show an image or media and carry a label. | Only this one can show content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
