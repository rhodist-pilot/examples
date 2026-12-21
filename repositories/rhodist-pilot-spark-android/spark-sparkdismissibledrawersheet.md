---
name: SparkDismissibleDrawerSheet
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/drawer/DismissibleDrawerSheet.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 76.46
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - input naming
  - locale aware formatting
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SparkDismissibleDrawerSheet

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkDismissibleDrawerSheet
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["SparkDismissibleDrawerSheet"]{1.0000, 0.8333, 0.3750, 0.8600, 0.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, drawerShape, drawerContainerColor, drawerContentColor, drawerTonalElevation, windowInsets, content. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DismissibleDrawerSheet · spark"] --> c["SparkDismissibleDrawerSheet"]
  c --> u0["DismissibleDrawerSheet · spark"]
```

**Components built on SparkDismissibleDrawerSheet**

- [DismissibleDrawerSheet · spark](spark-dismissibledrawersheet.md)

## Similarity

```mermaid
quadrantChart
    title SparkDismissibleDrawerSheet
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkDismissibleDrawerSheet: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.14, 0.43]
    Affix: [0.14, 0.32]
    Ai: [0.14, 0.68]
    AlertDescription: [0.14, 0.15]
    AlertDialog: [0.14, 0.41]
    AlertDialog.Body: [0.14, 0.54]
    AlertDialogProvider: [0.14, 0.62]
    AnimatedButtons: [0.14, 0.27]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Ai](spark-ai.md) | spark | Jetpack Compose | 87.0 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDescription](../rhodist-pilot-bits-ui/docs-alertdescription.md) | docs | Svelte | 55.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialog.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog.Body](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-body.md) | @spark-ui/components | React | 78.6 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogProvider](../rhodist-pilot-spark-web/spark-ui-components-alertdialogprovider.md) | @spark-ui/components | React | 83.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedButtons](../rhodist-pilot-spark-web/spark-animatedbuttons.md) | spark | React | 62.4 | Both can show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
