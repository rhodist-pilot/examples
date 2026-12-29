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
rhodist version: source-104857db1256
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

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 5 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Design Token Compliance

- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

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
