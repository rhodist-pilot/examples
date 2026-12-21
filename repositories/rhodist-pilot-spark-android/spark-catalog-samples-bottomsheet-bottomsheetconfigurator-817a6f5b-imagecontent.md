---
name: ImageContent
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/bottomsheet/BottomSheetConfigurator.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 55.45
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - loading state handling
  - pluralization
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ImageContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ImageContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ImageContent"]{1.0000, 1.0000, 0.5000, 0.1000, 0.0000, 0.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ImageContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ImageContent: [0.93, 0.50] radius: 8, color: #1a7f37
    ActiveIcon: [0.64, 0.69]
    AppIcon: [0.64, 0.39]
    AspectRatioDemo: [0.64, 0.68]
    CompanyAvatarPlaceholder: [0.64, 0.90]
    Icon · material3: [0.64, 0.97]
    Icon · spark-core: [0.64, 0.78]
    Illustration: [0.64, 0.97]
    IllustrationContent: [0.64, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [AppIcon](spark-catalog-appicon.md) | spark-catalog | Jetpack Compose | 48.8 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [AspectRatioDemo](../rhodist-pilot-bits-ui/docs-aspectratiodemo.md) | docs | Svelte | 66.0 | Both have an image that can show an image or media and carry a label. | Not found in either: what it is for. |
| [CompanyAvatarPlaceholder](spark-companyavatarplaceholder.md) | spark | Jetpack Compose | 79.6 | Both have an image that can show an image or media and carry a label. | Not found in either: what it is for. |
| [Icon · material3](../compose-material3/material3-commonmain-androidx-compose-material3-icon-icon.md) | material3 | Jetpack Compose | 90.1 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [Icon · spark-core](spark-core-icon.md) | spark-core | Jetpack Compose | 72.3 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [Illustration](spark-illustration.md) | spark | Jetpack Compose | 86.0 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [IllustrationContent](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-illustrationcontent.md) | spark-catalog | Jetpack Compose | 50.1 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
