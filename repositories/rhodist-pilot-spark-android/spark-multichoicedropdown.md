---
name: MultiChoiceDropdown
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/textfields/Dropdown.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 74.76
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
  - input documentation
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
  - DropdownEnum
  - MultiSelectDropdown
  - SingleChoiceDropdown
  - SingleSelectDropdown
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MultiChoiceDropdown

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MultiChoiceDropdown
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["MultiChoiceDropdown"]{0.8095, 0.2743, 0.7250, 0.7847, 0.8923, 0.3334, 0.9208, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### API Design

- **Input count.** The component takes 18 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: leadingContent (slot), dropdownContent (slot). _Effort: large._

#### Documentation

- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: selectedChoices, onSelectedClick. _Effort: small._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._
- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **File size.** The component is 585 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AnimatedVisibility"] --> c["MultiChoiceDropdown"]
  p1["MultipleChoiceExposedDropdownMenu"] --> c
  p2["SparkSelectTrailingIcon"] --> c
  c --> u0["MultiSelectDropdown"]
```

**Components built on MultiChoiceDropdown**

- [MultiSelectDropdown](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-multiselectdropdown.md)

## Similarity

```mermaid
quadrantChart
    title MultiChoiceDropdown
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MultiChoiceDropdown: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownEnum: [0.76, 0.28]
    MultiSelectDropdown: [0.76, 0.19]
    SingleChoiceDropdown: [0.76, 0.51]
    SingleSelectDropdown: [0.76, 0.19]
    Dropdown: [0.63, 0.51]
    SelectTextField: [0.53, 0.65]
    SliderSample: [0.43, 0.18]
    TextFieldWithDropdown: [0.29, 0.22]
```

The most similar is DropdownEnum. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DropdownEnum](spark-catalog-dropdownenum.md) | spark-catalog | Jetpack Compose | 61.3 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Not found in this one: what it is for. |
| [MultiSelectDropdown](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-multiselectdropdown.md) | spark-catalog | Jetpack Compose | 56.2 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Not found in either: what it is for. |
| [SingleChoiceDropdown](spark-singlechoicedropdown.md) | spark | Jetpack Compose | 75.2 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Not found in this one: what it is for. |
| [SingleSelectDropdown](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-singleselectdropdown.md) | spark-catalog | Jetpack Compose | 56.2 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Not found in this one: what it is for. |
| [Dropdown](spark-com-adevinta-spark-components-textfields-dropdown-355f2820-dropdown.md) | spark | Jetpack Compose | 75.1 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has room for content in a combo box. Only Dropdown has a menu that can open and close and show content, and has a menu in a combo box. Not found in this one: what it is for. |
| [SelectTextField](spark-selecttextfield.md) | spark | Jetpack Compose | 84.0 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has room for content in a combo box. Only SelectTextField has a text field that can submit a form, and has a menu that can open and close and show content. Not found in this one: what it is for. |
| [SliderSample](spark-catalog-slidersample.md) | spark-catalog | Jetpack Compose | 55.8 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only SliderSample has a slider that can be disabled and move in steps, and has a switch that can be disabled. Not found in this one: what it is for. |
| [TextFieldWithDropdown](spark-catalog-textfieldwithdropdown.md) | spark-catalog | Jetpack Compose | 58.1 | Both have a text field that can change a value and hold a value, have an image that can show an image or media, and have a button that can be pressed. | Only this one has a combo box that can open and close and change a value, and has a text field that can show content. Only TextFieldWithDropdown has text in a text field and a text field. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
