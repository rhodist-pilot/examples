---
name: Dropdown
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/textfields/Dropdown.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 75.11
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
  - DropdownEnum
  - SelectTextField
  - SingleChoiceDropdown
  - SingleSelectDropdown
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Dropdown

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dropdown
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Dropdown"]{0.8095, 0.2743, 0.7307, 0.8125, 0.8923, 0.3334, 0.9208, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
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

- **Input count.** The component takes 17 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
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
  p0["SparkSelectTrailingIcon"] --> c["Dropdown"]
```

## Similarity

```mermaid
quadrantChart
    title Dropdown
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dropdown · spark: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectTextField: [0.80, 0.65]
    DropdownEnum: [0.79, 0.27]
    SingleChoiceDropdown: [0.79, 0.50]
    SingleSelectDropdown: [0.79, 0.18]
    MultiChoiceDropdown: [0.63, 0.49]
    MultiSelectDropdown: [0.63, 0.18]
    Dropdown · spark: [0.51, 0.56]
    SliderSample: [0.39, 0.18]
```

The most similar is SelectTextField. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectTextField](spark-selecttextfield.md) | spark | Jetpack Compose | 84.0 | Both are combo boxes. Both have a menu that can open and close and show content, have a combo box that can open and close, and have a text field that can show content. | Only SelectTextField has a text field that can submit a form and ask for a kind of keyboard. |
| [DropdownEnum](spark-catalog-dropdownenum.md) | spark-catalog | Jetpack Compose | 61.3 | Both are combo boxes. Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has a menu that can open and close and show content, and has a menu in a combo box. Only DropdownEnum has room for content in a combo box. |
| [SingleChoiceDropdown](spark-singlechoicedropdown.md) | spark | Jetpack Compose | 75.2 | Both are combo boxes. Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has a menu that can open and close and show content, and has a menu in a combo box. Only SingleChoiceDropdown has room for content in a combo box. |
| [SingleSelectDropdown](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-singleselectdropdown.md) | spark-catalog | Jetpack Compose | 56.2 | Both are combo boxes. Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has a menu that can open and close and show content, and has a menu in a combo box. Only SingleSelectDropdown has room for content in a combo box. |
| [MultiChoiceDropdown](spark-multichoicedropdown.md) | spark | Jetpack Compose | 74.8 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has a menu that can open and close and show content, and has a menu in a combo box. Only MultiChoiceDropdown has room for content in a combo box. Not found in MultiChoiceDropdown: what it is for. |
| [MultiSelectDropdown](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-multiselectdropdown.md) | spark-catalog | Jetpack Compose | 56.2 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | Only this one has a menu that can open and close and show content, and has a menu in a combo box. Only MultiSelectDropdown has room for content in a combo box. Not found in MultiSelectDropdown: what it is for. |
| [Dropdown · spark](spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-dropdown.md) | spark | Jetpack Compose | 78.6 | Both are combo boxes. Both have a menu that can open and close and show content, and have a combo box that can open and close and change a value. | Only this one has a text field that can show content, be read-only and show a hint. |
| [SliderSample](spark-catalog-slidersample.md) | spark-catalog | Jetpack Compose | 55.8 | Both have a combo box that can open and close, change a value and hold a value, and have a text field that can show content. | This one is a combo box and SliderSample is a slider. Only this one has a menu that can open and close, and has a menu in a combo box and room for content in a menu. Only SliderSample has a slider that can be disabled and move in steps, and has a switch that can be disabled. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
