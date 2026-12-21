---
name: SelectTextField
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/textfields/Dropdown.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 84.05
findings:
  - controlled uncontrolled support
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - focus management
  - form field name
  - input defaults
  - input naming
  - loading state handling
  - small files
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - Dropdown
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SelectTextField

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectTextField
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SelectTextField"]{0.8095, 1.0000, 0.7179, 0.8125, 0.8923, 0.3334, 0.9208, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### API Design

- **Input count.** The component takes 21 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: leadingContent (slot), dropdownContent (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._
- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### Documentation

- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **File size.** The component is 585 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkSelectTrailingIcon"] --> c["SelectTextField"]
```

## Similarity

```mermaid
quadrantChart
    title SelectTextField
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectTextField: [0.93, 0.50] radius: 8, color: #1a7f37
    Dropdown · spark: [0.80, 0.35]
    DropdownEnum: [0.69, 0.12]
    SingleChoiceDropdown: [0.69, 0.35]
    SingleSelectDropdown: [0.69, 0.04]
    MultiChoiceDropdown: [0.53, 0.35]
    MultiSelectDropdown: [0.53, 0.04]
    Dropdown · spark: [0.46, 0.41]
    TextFieldCommonConfigurationView: [0.39, 0.56]
```

The most similar is Dropdown · spark. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Dropdown · spark](spark-com-adevinta-spark-components-textfields-dropdown-355f2820-dropdown.md) | spark | Jetpack Compose | 75.1 | Both are combo boxes. Both have a menu that can open and close and show content, have a combo box that can open and close, and have a text field that can show content. | Only this one has a text field that can submit a form and ask for a kind of keyboard. |
| [DropdownEnum](spark-catalog-dropdownenum.md) | spark-catalog | Jetpack Compose | 61.3 | Both are combo boxes. Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has a text field that can submit a form, and has a menu that can open and close and show content. Only DropdownEnum has room for content in a combo box. |
| [SingleChoiceDropdown](spark-singlechoicedropdown.md) | spark | Jetpack Compose | 75.2 | Both are combo boxes. Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has a text field that can submit a form, and has a menu that can open and close and show content. Only SingleChoiceDropdown has room for content in a combo box. |
| [SingleSelectDropdown](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-singleselectdropdown.md) | spark-catalog | Jetpack Compose | 56.2 | Both are combo boxes. Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has a text field that can submit a form, and has a menu that can open and close and show content. Only SingleSelectDropdown has room for content in a combo box. |
| [MultiChoiceDropdown](spark-multichoicedropdown.md) | spark | Jetpack Compose | 74.8 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has a text field that can submit a form, and has a menu that can open and close and show content. Only MultiChoiceDropdown has room for content in a combo box. Not found in MultiChoiceDropdown: what it is for. |
| [MultiSelectDropdown](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-multiselectdropdown.md) | spark-catalog | Jetpack Compose | 56.2 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has a text field that can submit a form, and has a menu that can open and close and show content. Only MultiSelectDropdown has room for content in a combo box. Not found in MultiSelectDropdown: what it is for. |
| [Dropdown · spark](spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-dropdown.md) | spark | Jetpack Compose | 78.6 | Both are combo boxes. Both have a menu that can open and close and show content, and have a combo box that can open and close and change a value. | Only this one has a text field that can submit a form, ask for a kind of keyboard and show content. |
| [TextFieldCommonConfigurationView](../rhodist-pilot-spark-ios/sparkdemo-textfieldcommonconfigurationview.md) | SparkDemo | SwiftUI | 87.5 | Both are combo boxes. Both have a text field that can ask for a kind of keyboard and show a hint, and have a combo box that can change a value and hold a value. | Only this one has a text field that can submit a form, has a menu that can open and close, and has a combo box that can open and close. Only TextFieldCommonConfigurationView has a switch that can change a value and be on or off, and has a list in a combo box. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
