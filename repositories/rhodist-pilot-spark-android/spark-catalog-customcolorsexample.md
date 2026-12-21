---
name: CustomColorsExample
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/gauge/SegmentedGaugeExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 42.97
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few hardcoded values
  - few runtime dependencies
  - spacing tokens
  - state coverage
  - style overrides
  - test existence
  - text overflow handling
  - theme compatibility
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# CustomColorsExample

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CustomColorsExample
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["CustomColorsExample"]{0.4886, 0.5000, 0.1000, 0.0000, 0.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the 5 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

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

#### Design Token Compliance

- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SegmentedGauge"] --> c["CustomColorsExample"]
  p1["SegmentedGaugeShort"] --> c
```

## Similarity

```mermaid
quadrantChart
    title CustomColorsExample
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CustomColorsExample: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogDemoCustom: [0.18, 0.77]
    FiveSegmentTypesExample: [0.18, 0.50]
    Item: [0.18, 0.77]
    PriceLevelExample: [0.18, 0.50]
    SizesExample: [0.18, 0.54]
    ThreeSegmentTypesExample: [0.18, 0.50]
    Callout: [0.16, 0.78]
    Menu: [0.16, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DialogDemoCustom](../rhodist-pilot-bits-ui/docs-dialogdemocustom.md) | docs | Svelte | 59.0 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [FiveSegmentTypesExample](spark-catalog-fivesegmenttypesexample.md) | spark-catalog | Jetpack Compose | 43.0 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [Item](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-examples-command-raycast-item-item.md) | docs | Svelte | 59.4 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [PriceLevelExample](spark-catalog-pricelevelexample.md) | spark-catalog | Jetpack Compose | 43.0 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [SizesExample](spark-catalog-sizesexample.md) | spark-catalog | Jetpack Compose | 45.1 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [ThreeSegmentTypesExample](spark-catalog-threesegmenttypesexample.md) | spark-catalog | Jetpack Compose | 43.0 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [Callout](../rhodist-pilot-bits-ui/docs-callout.md) | docs | Svelte | 59.6 | Both can show content, and have text and room for content. | Only Callout can appear only sometimes. Not found in either: what it is for. |
| [Menu](../rhodist-pilot-naive-ui/naive-ui-menu.md) | naive-ui | Vue | 47.3 | Both can show content, and have text and room for content. | Only Menu can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
