---
name: ColorSelector
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/ColorSelector.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 60.28
findings:
  - border tokens
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - empty state handling
  - error containment
  - few hardcoded values
  - few runtime dependencies
  - loading state handling
  - pluralization
  - rtl layout awareness
  - semantic elements
  - small files
  - spacing tokens
  - state coverage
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

# ColorSelector

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ColorSelector
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ColorSelector"]{0.6667, 0.7606, 0.9286, 0.5714, 0.0000, 0.0000, 0.9989, 1.0000, 0.4000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Right-to-left layout.** The layout has 2 styles fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Documentation

- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Hardcoded values.** The styles contain 4 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Code Quality

- **File size.** The component is 304 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ColorPickerDialog"] --> c["ColorSelector"]
```

## Similarity

```mermaid
quadrantChart
    title ColorSelector
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ColorSelector: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorPickerDialog: [0.71, 0.38]
    IconPickerDialog: [0.71, 0.52]
    ModalScaffold: [0.68, 0.96]
    PhoneLandscapeModalScaffold: [0.66, 0.61]
    PhonePortraitModalScaffold: [0.66, 0.71]
    IconPickerItem: [0.63, 0.54]
    EdgeToEdgeExample: [0.55, 0.35]
    DialogScaffold: [0.50, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ColorPickerDialog](spark-catalog-colorpickerdialog.md) | spark-catalog | Jetpack Compose | 52.9 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a navigation in a dialog. | Only this one can be pressed, and has text that can show content. |
| [IconPickerDialog](spark-catalog-iconpickerdialog.md) | spark-catalog | Jetpack Compose | 61.4 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a navigation in a dialog. | Only this one can be pressed, and has text that can show content. |
| [ModalScaffold](spark-modalscaffold.md) | spark | Jetpack Compose | 87.9 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a navigation in a dialog. | Only this one can be pressed, has text that can show content, and has a list. |
| [PhoneLandscapeModalScaffold](spark-phonelandscapemodalscaffold.md) | spark | Jetpack Compose | 66.9 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a region in a dialog. | Only this one can be pressed, has text that can show content, and has a navigation in a dialog. |
| [PhonePortraitModalScaffold](spark-phoneportraitmodalscaffold.md) | spark | Jetpack Compose | 73.0 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a region in a dialog. | Only this one can be pressed, has text that can show content, and has a navigation in a dialog. |
| [IconPickerItem](spark-catalog-iconpickeritem.md) | spark-catalog | Jetpack Compose | 62.7 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have text that can show content. | Only IconPickerItem has an image that can show an image or media and carry a label. |
| [EdgeToEdgeExample](spark-catalog-edgetoedgeexample.md) | spark-catalog | Jetpack Compose | 51.5 | Both are dialogs. Both can appear elsewhere on the page and be pressed, have a navigation that can show content, and have a region that can show content. | Only this one has text that can show content. Only EdgeToEdgeExample can scroll, and has an image that can show an image or media and carry a label. |
| [DialogScaffold](spark-dialogscaffold.md) | spark | Jetpack Compose | 66.2 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, and have a navigation in a dialog and room for content in a navigation. | Only this one can be pressed, has a region that can show content, and has text that can show content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
