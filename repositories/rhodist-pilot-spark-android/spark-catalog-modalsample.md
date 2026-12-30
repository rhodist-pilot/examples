---
name: ModalSample
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/dialog/modal/ModalSample.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 54.78
findings:
  - boolean input hygiene
  - button name
  - component description
  - composed content
  - edge case coverage
  - element access
  - error containment
  - few runtime dependencies
  - few todos
  - form field name
  - form integration
  - input documentation
  - loading state handling
  - style overrides
  - test existence
  - text overflow handling
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ModalSample

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ModalSample
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ModalSample"]{0.6190, 1.0000, 0.6667, 0.3750, 0.0000, 0.0000, 0.9500, 1.0000, 0.3333, 0.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: paddingValues, withButtons, withContent. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._
- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: withButtons / withContent. Combine them into a single input that lists the options. _Effort: large._
- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ModalScaffold"] --> c["ModalSample"]
  p1["SnackbarHost"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ModalSample
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ModalSample: [0.93, 0.50] radius: 8, color: #1a7f37
    EdgeToEdgeExample: [0.64, 0.45]
    IconPickerItem: [0.61, 0.63]
    ColorSelector: [0.48, 0.59]
    ColorPickerDialog: [0.41, 0.47]
    IconPickerDialog: [0.41, 0.61]
    ChipSuggestion: [0.41, 0.39]
    ModalScaffold: [0.40, 0.97]
    PhoneLandscapeModalScaffold: [0.38, 0.70]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [EdgeToEdgeExample](spark-catalog-edgetoedgeexample.md) | spark-catalog | Jetpack Compose | 51.5 | Both are dialogs. Both can scroll, have a navigation that can show content, have a region that can show content, and have an image that can show an image or media. | Only this one has a text field that can react to focus, change a value and hold a value. |
| [IconPickerItem](spark-catalog-iconpickeritem.md) | spark-catalog | Jetpack Compose | 62.7 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have an image that can show an image or media. | Only this one can scroll, and has a text field that can react to focus and change a value. |
| [ColorSelector](spark-catalog-colorselector.md) | spark-catalog | Jetpack Compose | 60.3 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have text that can show content. | Only this one can scroll, and has a text field that can react to focus and change a value. |
| [ColorPickerDialog](spark-catalog-colorpickerdialog.md) | spark-catalog | Jetpack Compose | 52.9 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a navigation in a dialog. | Only this one can scroll, and has a text field that can react to focus and change a value. |
| [IconPickerDialog](spark-catalog-iconpickerdialog.md) | spark-catalog | Jetpack Compose | 61.4 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a navigation in a dialog. | Only this one can scroll, and has a text field that can react to focus and change a value. |
| [ChipSuggestion](spark-catalog-chipsuggestion.md) | spark-catalog | Jetpack Compose | 48.2 | Both have a text field that can react to focus, change a value and hold a value, and have an image that can show an image or media. | This one is a dialog and ChipSuggestion is a text field. Only this one can scroll, has a navigation that can show content, and has a region that can show content. Only ChipSuggestion has an image in a text field. |
| [ModalScaffold](spark-modalscaffold.md) | spark | Jetpack Compose | 87.9 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a navigation in a dialog. | Only this one can scroll, and has a text field that can react to focus and change a value. |
| [PhoneLandscapeModalScaffold](spark-phonelandscapemodalscaffold.md) | spark | Jetpack Compose | 66.9 | Both are dialogs. Both can appear elsewhere on the page, have a navigation that can show content, have a region that can show content, and have a region in a dialog. | Only this one can scroll, and has a text field that can react to focus and change a value. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
