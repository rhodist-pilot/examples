---
name: AspectRatioDemo
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/aspect-ratio-demo.svelte
framework: Svelte
written or installed: written
owner: none
score: 66.03
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# AspectRatioDemo

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AspectRatioDemo
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["AspectRatioDemo"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AspectRatio.Root"] --> c["AspectRatioDemo"]
```

## Similarity

```mermaid
quadrantChart
    title AspectRatioDemo
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AspectRatioDemo: [0.93, 0.50] radius: 8, color: #1a7f37
    ActiveIcon: [0.64, 0.52]
    AppIcon: [0.64, 0.21]
    CompanyAvatarPlaceholder: [0.64, 0.73]
    Icon · material3: [0.64, 0.90]
    Icon · spark-core: [0.64, 0.61]
    Illustration: [0.64, 0.83]
    IllustrationContent · spark-catalog: [0.64, 0.24]
    IllustrationContent · spark-catalog: [0.64, 0.24]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [AppIcon](../rhodist-pilot-spark-android/spark-catalog-appicon.md) | spark-catalog | Jetpack Compose | 48.8 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [CompanyAvatarPlaceholder](../rhodist-pilot-spark-android/spark-companyavatarplaceholder.md) | spark | Jetpack Compose | 79.6 | Both have an image that can show an image or media and carry a label. | Not found in either: what it is for. |
| [Icon · material3](../compose-material3/material3-commonmain-androidx-compose-material3-icon-icon.md) | material3 | Jetpack Compose | 90.1 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [Icon · spark-core](../rhodist-pilot-spark-android/spark-core-icon.md) | spark-core | Jetpack Compose | 72.3 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [Illustration](../rhodist-pilot-spark-android/spark-illustration.md) | spark | Jetpack Compose | 86.0 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [IllustrationContent · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-illustrationcontent.md) | spark-catalog | Jetpack Compose | 50.1 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
| [IllustrationContent · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-illustrationcontent.md) | spark-catalog | Jetpack Compose | 50.1 | Both have an image that can show an image or media and carry a label. | Not found in this one: what it is for. |
