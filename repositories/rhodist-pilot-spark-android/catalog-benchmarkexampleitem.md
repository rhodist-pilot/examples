---
name: BenchmarkExampleItem
repository: rhodist-pilot/spark-android
source: catalog/src/main/kotlin/com/adevinta/spark/catalog/BenchmarkActivity.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 53.38
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few hardcoded values
  - few runtime dependencies
  - input documentation
  - no debug output
  - simple functions
  - spacing tokens
  - state coverage
  - style overrides
  - test existence
  - text overflow handling
  - theme compatibility
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# BenchmarkExampleItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BenchmarkExampleItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["BenchmarkExampleItem"]{0.6824, 0.7500, 0.0714, 0.0000, 0.4286, 0.7958, 1.0000, 0.6000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: componentName, example, snackbarHostState. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 2 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Debug leftovers.** The component contains 1 debugging statement left over from development. Remove it. _Effort: small._
- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title BenchmarkExampleItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BenchmarkExampleItem: [0.93, 0.50] radius: 8, color: #1a7f37
    A11YLabel: [0.12, 0.84]
    AccordionDemo: [0.12, 0.51]
    AccordionDemoCustom: [0.12, 0.64]
    AccordionDemoCustomItem: [0.12, 0.55]
    AccordionDemoMultiple: [0.12, 0.64]
    AccordionDemoSingle: [0.12, 0.64]
    AccordionDemoTransitions: [0.12, 0.51]
    AlertDialog.Description: [0.12, 0.83]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11YLabel](../rhodist-pilot-spark-ios/spark-a11ylabel.md) | Spark | UIKit | 73.7 | Both have text. | Not found in this one: what it is for. |
| [AccordionDemo](../rhodist-pilot-bits-ui/docs-accordiondemo.md) | docs | Svelte | 54.1 | Both have text. | Only AccordionDemo can appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [AccordionDemoCustom](../rhodist-pilot-bits-ui/docs-accordiondemocustom.md) | docs | Svelte | 61.5 | Both have text. | Only AccordionDemoCustom can appear only sometimes, and has an icon that can be hidden and draw a picture. Not found in either: what it is for. |
| [AccordionDemoCustomItem](../rhodist-pilot-bits-ui/docs-accordiondemocustomitem.md) | docs | Svelte | 56.6 | Both have text. | Only AccordionDemoCustomItem can show content. Not found in either: what it is for. |
| [AccordionDemoMultiple](../rhodist-pilot-bits-ui/docs-accordiondemomultiple.md) | docs | Svelte | 61.5 | Both have text. | Only AccordionDemoMultiple can appear only sometimes, and has an icon that can be hidden and draw a picture. Not found in either: what it is for. |
| [AccordionDemoSingle](../rhodist-pilot-bits-ui/docs-accordiondemosingle.md) | docs | Svelte | 61.5 | Both have text. | Only AccordionDemoSingle can appear only sometimes, and has an icon that can be hidden and draw a picture. Not found in either: what it is for. |
| [AccordionDemoTransitions](../rhodist-pilot-bits-ui/docs-accordiondemotransitions.md) | docs | Svelte | 54.1 | Both have text. | Only AccordionDemoTransitions can appear only sometimes and show content. Not found in either: what it is for. |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both have text. | Only AlertDialog.Description has text that can show content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
