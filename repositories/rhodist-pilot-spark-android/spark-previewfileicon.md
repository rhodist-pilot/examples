---
name: PreviewFileIcon
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/fileupload/PreviewFile.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 80.99
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - simple functions
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# PreviewFileIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PreviewFileIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PreviewFileIcon"]{1.0000, 1.0000, 0.8000, 0.3750, 0.8600, 0.0000, 0.9625, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: mimeType, name, error. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["PreviewFileIcon"] --> u0["PreviewFile"]
```

**Components built on PreviewFileIcon**

- [PreviewFile](spark-previewfile.md)

## Similarity

```mermaid
quadrantChart
    title PreviewFileIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PreviewFileIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    ActiveIcon: [0.64, 0.27]
    AppIcon: [0.64, 0.03]
    AspectRatioDemo: [0.64, 0.25]
    CompanyAvatarPlaceholder: [0.64, 0.48]
    Icon · material3: [0.64, 0.65]
    Icon · spark-core: [0.64, 0.36]
    Illustration: [0.64, 0.58]
    IllustrationContent: [0.64, 0.03]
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
