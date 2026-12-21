---
name: FileUploadWrapperSamples
repository: rhodist-pilot/spark-android
source: spark/src/samples/kotlin/com/adevinta/spark/components/fileupload/FileUploadSamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 76.1
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few runtime dependencies
  - state coverage
  - style overrides
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FileUploadWrapperSamples

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FileUploadWrapperSamples
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["FileUploadWrapperSamples"]{1.0000, 1.0000, 0.5000, 0.1000, 0.8923, 0.3334, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling.

### Findings

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ButtonTinted"] --> c["FileUploadWrapperSamples"]
  p1["FileUploadPattern"] --> c
  p2["VerticalSpacer"] --> c
```

## Similarity

```mermaid
quadrantChart
    title FileUploadWrapperSamples
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FileUploadWrapperSamples: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseSparkButton: [0.68, 0.63]
    ButtonContrast: [0.66, 0.75]
    ButtonFilled: [0.66, 0.79]
    ButtonGhost: [0.66, 0.78]
    ButtonIntentScenario: [0.66, 0.24]
    ButtonLoadingScenario: [0.66, 0.24]
    ButtonOutlined: [0.66, 0.63]
    ButtonStaticScenario: [0.66, 0.24]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseSparkButton](spark-basesparkbutton.md) | spark | Jetpack Compose | 84.1 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Only this one has room for content. Not found in this one: what it is for. |
| [ButtonContrast](spark-buttoncontrast.md) | spark | Jetpack Compose | 90.8 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonFilled](spark-buttonfilled.md) | spark | Jetpack Compose | 93.3 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonGhost](spark-buttonghost.md) | spark | Jetpack Compose | 92.8 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonIntentScenario](spark-catalog-buttonintentscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonLoadingScenario](spark-catalog-buttonloadingscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonOutlined](spark-buttonoutlined.md) | spark | Jetpack Compose | 83.8 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |
| [ButtonStaticScenario](spark-catalog-buttonstaticscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both have an image that can show an image or media and carry a label, and have a button that can be disabled and be pressed. | Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
