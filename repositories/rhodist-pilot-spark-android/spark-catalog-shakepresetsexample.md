---
name: ShakePresetsExample
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/animation/AnimationExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 52.37
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - small files
  - state coverage
  - style overrides
  - test existence
  - text overflow handling
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ShakePresetsExample

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ShakePresetsExample
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["ShakePresetsExample"]{1.0000, 0.5000, 0.1000, 0.0000, 0.0000, 0.9064, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **File size.** The component is 637 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ShakePresetsExample
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ShakePresetsExample: [0.93, 0.50] radius: 8, color: #1a7f37
    A11YLabel: [0.12, 0.85]
    AccordionDemo: [0.12, 0.53]
    AccordionDemoCustom: [0.12, 0.65]
    AccordionDemoCustomItem: [0.12, 0.57]
    AccordionDemoMultiple: [0.12, 0.65]
    AccordionDemoSingle: [0.12, 0.65]
    AccordionDemoTransitions: [0.12, 0.53]
    AlertDialog.Description: [0.12, 0.85]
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
