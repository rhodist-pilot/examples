---
name: SingleChoiceDropdown
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/textfields/Dropdown.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 75.18
findings:
  - controlled uncontrolled support
  - edge case coverage
  - error containment
  - few hardcoded values
  - few inputs
  - few runtime dependencies
  - focus management
  - form field name
  - input defaults
  - input naming
  - loading state handling
  - small files
  - spacing tokens
  - theme compatibility
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - Dropdown
  - DropdownEnum
  - MultiChoiceDropdown
  - MultiSelectDropdown
  - SingleSelectDropdown
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SingleChoiceDropdown

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SingleChoiceDropdown
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SingleChoiceDropdown"]{0.8095, 0.2743, 0.7375, 0.8125, 0.8923, 0.3334, 0.9208, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### API Design

- **Input count.** The component takes 16 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: leadingContent (slot), dropdownContent (slot). Rename them to match. _Effort: large._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._
- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### Documentation

- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **File size.** The component is 585 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SingleChoiceExposedDropdownMenu"] --> c["SingleChoiceDropdown"]
  p1["SparkSelectTrailingIcon"] --> c
  c --> u0["DropdownEnum"]
  c --> u1["SingleSelectDropdown"]
```

**Components built on SingleChoiceDropdown**

- [DropdownEnum](spark-catalog-dropdownenum.md)
- [SingleSelectDropdown](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-singleselectdropdown.md)

## Similarity

```mermaid
quadrantChart
    title SingleChoiceDropdown
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SingleChoiceDropdown: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownEnum: [0.91, 0.27]
    SingleSelectDropdown: [0.91, 0.18]
    Dropdown: [0.79, 0.50]
    MultiChoiceDropdown: [0.76, 0.49]
    MultiSelectDropdown: [0.76, 0.18]
    SelectTextField: [0.69, 0.65]
    SliderSample: [0.43, 0.18]
    TextFieldCommonConfigurationView: [0.38, 0.71]
```

The most similar is DropdownEnum. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DropdownEnum](spark-catalog-dropdownenum.md) | spark-catalog | Jetpack Compose | 61.3 | Both are combo boxes. Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | — |
| [SingleSelectDropdown](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-singleselectdropdown.md) | spark-catalog | Jetpack Compose | 56.2 | Both are combo boxes. Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | — |
| [Dropdown](spark-com-adevinta-spark-components-textfields-dropdown-355f2820-dropdown.md) | spark | Jetpack Compose | 75.1 | Both are combo boxes. Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has room for content in a combo box. Only Dropdown has a menu that can open and close and show content, and has a menu in a combo box. |
| [MultiChoiceDropdown](spark-multichoicedropdown.md) | spark | Jetpack Compose | 74.8 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Not found in MultiChoiceDropdown: what it is for. |
| [MultiSelectDropdown](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-multiselectdropdown.md) | spark-catalog | Jetpack Compose | 56.2 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Not found in MultiSelectDropdown: what it is for. |
| [SelectTextField](spark-selecttextfield.md) | spark | Jetpack Compose | 84.0 | Both are combo boxes. Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has room for content in a combo box. Only SelectTextField has a text field that can submit a form, and has a menu that can open and close and show content. |
| [SliderSample](spark-catalog-slidersample.md) | spark-catalog | Jetpack Compose | 55.8 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | This one is a combo box and SliderSample is a slider. Only SliderSample has a slider that can be disabled and move in steps, and has a switch that can be disabled. |
| [TextFieldCommonConfigurationView](../rhodist-pilot-spark-ios/sparkdemo-textfieldcommonconfigurationview.md) | SparkDemo | SwiftUI | 87.5 | Both are combo boxes. Both have a combo box that can change a value and hold a value, and have a text field that can show a hint and change a value. | Only this one has a combo box that can open and close, and has a text field that can show content and be read-only. Only TextFieldCommonConfigurationView has a text field that can ask for a kind of keyboard, and has a switch that can change a value and be on or off. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
