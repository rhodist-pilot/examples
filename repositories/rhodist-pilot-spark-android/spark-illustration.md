---
name: Illustration
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/image/Illustration.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 86
findings:
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input naming
  - locale aware formatting
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - ActiveIcon
  - AppIcon
  - Icon · material3
  - Icon · spark-core
  - IllustrationContent · spark-catalog
  - IllustrationContent · spark-catalog
  - Img
  - NzImageView
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Illustration

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Illustration
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Illustration"]{1.0000, 1.0000, 0.8055, 0.8125, 0.8600, 0.3334, 1.0000, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: bitmap (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Documentation

- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Illustration"] --> u0["AppIcon"]
  c --> u1["ConfiguredPopover"]
  c --> u2["IllustrationContent · spark-catalog"]
  c --> u3["IllustrationContent · spark-catalog"]
  c --> u4["WipIllustration"]
```

**Components built on Illustration**

- [AppIcon](spark-catalog-appicon.md)
- [ConfiguredPopover](spark-catalog-configuredpopover.md)
- [IllustrationContent · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-illustrationcontent.md)
- [IllustrationContent · spark-catalog](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-illustrationcontent.md)
- [WipIllustration](spark-catalog-wipillustration.md)

## Similarity

```mermaid
quadrantChart
    title Illustration
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Illustration: [0.93, 0.50] radius: 8, color: #1a7f37
    ActiveIcon: [0.80, 0.18]
    AppIcon: [0.80, 0.03]
    Icon · material3: [0.80, 0.57]
    Icon · spark-core: [0.80, 0.27]
    IllustrationContent · spark-catalog: [0.80, 0.03]
    IllustrationContent · spark-catalog: [0.80, 0.03]
    Img: [0.80, 0.05]
    NzImageView: [0.80, 0.36]
```

The most similar is ActiveIcon. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [AppIcon](spark-catalog-appicon.md) | spark-catalog | Jetpack Compose | 48.8 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [Icon · material3](../compose-material3/material3-commonmain-androidx-compose-material3-icon-icon.md) | material3 | Jetpack Compose | 90.1 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [Icon · spark-core](spark-core-icon.md) | spark-core | Jetpack Compose | 72.3 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [IllustrationContent · spark-catalog](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-illustrationcontent.md) | spark-catalog | Jetpack Compose | 50.1 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [IllustrationContent · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-illustrationcontent.md) | spark-catalog | Jetpack Compose | 50.1 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [Img](../rhodist-pilot-bits-ui/docs-img.md) | docs | Svelte | 59.0 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [NzImageView](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzimageview.md) | ng-zorro-antd | Angular | 77.8 | Both are images. Both have an image that can show an image or media and carry a label. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
