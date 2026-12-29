---
name: Scaffold
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/scaffold/Scaffold.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 77.67
findings:
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - input naming
  - pluralization
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - AlertDialog.Footer
  - AlertDialog.Header
  - Carousel
  - Dialog.Footer
  - Dialog.Header
  - Drawer.Header
  - PageHeader
  - Popover.Header
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Scaffold

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Scaffold
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Scaffold"]{1.0000, 0.8333, 0.6250, 0.8600, 0.3334, 1.0000, 1.0000, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: topBar (slot), bottomBar (slot), snackbarHost (slot), floatingActionButton (slot), content (slot). Rename them to match. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Scaffold
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Scaffold: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Footer: [0.77, 0.50]
    AlertDialog.Header: [0.77, 0.50]
    Carousel: [0.77, 0.56]
    Dialog.Footer: [0.77, 0.50]
    Dialog.Header: [0.77, 0.50]
    Drawer.Header: [0.77, 0.50]
    PageHeader: [0.77, 0.13]
    Popover.Header: [0.77, 0.50]
```

The most similar is AlertDialog.Footer. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Footer](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-footer.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [AlertDialog.Header](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [Carousel](../rhodist-pilot-spark-web/spark-ui-components-carousel.md) | @spark-ui/components | React | 81.5 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [Dialog.Footer](../rhodist-pilot-spark-web/spark-ui-components-dialog-footer.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [Dialog.Header](../rhodist-pilot-spark-web/spark-ui-components-dialog-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [Drawer.Header](../rhodist-pilot-spark-web/spark-ui-components-drawer-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [PageHeader](../rhodist-pilot-bits-ui/docs-pageheader.md) | docs | Svelte | 55.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |
| [Popover.Header](../rhodist-pilot-spark-web/spark-ui-components-popover-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
