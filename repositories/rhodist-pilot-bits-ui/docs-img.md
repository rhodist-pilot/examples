---
name: Img
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/markdown/img.svelte
framework: Svelte
written or installed: written
owner: none
score: 58.96
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
  - validated urls
very similar components:
  - ActiveIcon
  - AppIcon
  - Icon · material3
  - Icon · spark-core
  - Illustration
  - IllustrationContent · spark-catalog
  - IllustrationContent · spark-catalog
  - NzImageView
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Img

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Img
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Img"]{1.0000, 1.0000, 0.2000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.7500, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: class, src, alt. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: class, src, alt. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Bundle size.** The raw bundle is 100986 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 106.5 KB of code from outside its repository, most of it from tailwind-merge, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 8947 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Img
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Img: [0.93, 0.50] radius: 8, color: #1a7f37
    ActiveIcon: [0.80, 0.63]
    AppIcon: [0.80, 0.33]
    Icon · material3: [0.80, 0.97]
    Icon · spark-core: [0.80, 0.72]
    Illustration: [0.80, 0.95]
    IllustrationContent · spark-catalog: [0.80, 0.35]
    IllustrationContent · spark-catalog: [0.80, 0.35]
    NzImageView: [0.80, 0.81]
```

The most similar is ActiveIcon. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [AppIcon](../rhodist-pilot-spark-android/spark-catalog-appicon.md) | spark-catalog | Jetpack Compose | 48.8 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [Icon · material3](../compose-material3/material3-commonmain-androidx-compose-material3-icon-icon.md) | material3 | Jetpack Compose | 90.1 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [Icon · spark-core](../rhodist-pilot-spark-android/spark-core-icon.md) | spark-core | Jetpack Compose | 72.3 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [Illustration](../rhodist-pilot-spark-android/spark-illustration.md) | spark | Jetpack Compose | 86.0 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [IllustrationContent · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-illustrationcontent.md) | spark-catalog | Jetpack Compose | 50.1 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [IllustrationContent · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-illustrationcontent.md) | spark-catalog | Jetpack Compose | 50.1 | Both are images. Both have an image that can show an image or media and carry a label. | — |
| [NzImageView](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzimageview.md) | ng-zorro-antd | Angular | 77.8 | Both are images. Both have an image that can show an image or media and carry a label. | — |
