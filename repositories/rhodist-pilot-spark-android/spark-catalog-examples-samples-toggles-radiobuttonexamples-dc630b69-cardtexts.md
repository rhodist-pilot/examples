---
name: CardTexts
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/RadioButtonExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 63.34
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - style overrides
  - test existence
  - text overflow handling
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# CardTexts

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CardTexts
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["CardTexts"]{1.0000, 0.7500, 0.3750, 0.0000, 0.0000, 1.0000, 1.0000, 0.6667, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title, helper. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title CardTexts
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CardTexts · spark-catalog: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Description: [0.66, 0.67]
    AlertDialogDescription: [0.66, 0.67]
    AvatarFallback: [0.66, 0.95]
    CardTexts · spark-catalog: [0.66, 0.50]
    CardTexts · spark-catalog: [0.66, 0.50]
    Dialog.Description: [0.66, 0.67]
    DialogDescription · base-ui/react: [0.66, 0.78]
    DialogDescription · radix-ui/react-dialog: [0.66, 0.68]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text that can show content. | — |
| [AlertDialogDescription](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are text. Both have text that can show content. | — |
| [AvatarFallback](../mui-base-ui/base-ui-react-avatarfallback.md) | @base-ui/react | React | 90.3 | Both are text. Both have text that can show content. | — |
| [CardTexts · spark-catalog](spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | — |
| [CardTexts · spark-catalog](spark-catalog-catalog-examples-samples-toggles-switchexamples-3c179788-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | — |
| [Dialog.Description](../rhodist-pilot-spark-web/spark-ui-components-dialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text that can show content. | — |
| [DialogDescription · @base-ui/react](../mui-base-ui/base-ui-react-dialogdescription.md) | @base-ui/react | React | 80.3 | Both are text. Both have text that can show content. | — |
| [DialogDescription · @radix-ui/react-dialog](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogdescription.md) | @radix-ui/react-dialog | React | 74.2 | Both are text. Both have text that can show content. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
