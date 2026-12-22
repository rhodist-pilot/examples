---
name: Dropdown
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 78.56
findings:
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - focus management
  - form field name
  - input documentation
  - input naming
  - semantic elements
  - small files
  - tree shakability
  - usage guidance
  - visual regression baseline
very similar components: none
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
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Dropdown"]{0.4000, 1.0000, 0.8571, 0.6875, 0.8923, 0.3334, 0.8333, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._
- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: expanded, onExpandedChange, onDismissRequest, dropdownLabel, modifier, popupDropdownContent. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Code Quality

- **File size.** The component is 1013 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: dropdownLabel (slot), popupDropdownContent (slot). _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Dropdown
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dropdown · spark: [0.93, 0.50] radius: 8, color: #1a7f37
    Dropdown · spark: [0.51, 0.44]
    SelectTextField: [0.46, 0.59]
    ColorTokensConfigurationItemView: [0.44, 0.64]
    EnumConfigurationItemView: [0.44, 0.48]
    OptionalEnumConfigurationItemView: [0.44, 0.44]
    OptionalPickerConfigurationItemView: [0.44, 0.40]
    PickerConfigurationItemView: [0.44, 0.36]
    ThemeConfigurationItemView: [0.44, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Dropdown · spark](spark-com-adevinta-spark-components-textfields-dropdown-355f2820-dropdown.md) | spark | Jetpack Compose | 75.1 | Both are combo boxes. Both have a menu that can open and close and show content, and have a combo box that can open and close and change a value. | Only Dropdown · spark has a text field that can show content, be read-only and show a hint. |
| [SelectTextField](spark-selecttextfield.md) | spark | Jetpack Compose | 84.0 | Both are combo boxes. Both have a menu that can open and close and show content, and have a combo box that can open and close and change a value. | Only SelectTextField has a text field that can submit a form, ask for a kind of keyboard and show content. |
| [ColorTokensConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-colortokensconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both are combo boxes. Both have a combo box that can change a value and hold a value. | Only this one has a menu that can open and close and show content, and has a combo box that can open and close. Only ColorTokensConfigurationItemView can appear only sometimes. |
| [EnumConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-enumconfigurationitemview.md) | SparkDemo | SwiftUI | 77.4 | Both are combo boxes. Both have a combo box that can change a value and hold a value. | Only this one has a menu that can open and close and show content, and has a combo box that can open and close. Only EnumConfigurationItemView can appear only sometimes. |
| [OptionalEnumConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-optionalenumconfigurationitemview.md) | SparkDemo | SwiftUI | 75.0 | Both are combo boxes. Both have a combo box that can change a value and hold a value. | Only this one has a menu that can open and close and show content, and has a combo box that can open and close. Only OptionalEnumConfigurationItemView can appear only sometimes. |
| [OptionalPickerConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-optionalpickerconfigurationitemview.md) | SparkDemo | SwiftUI | 72.5 | Both are combo boxes. Both have a combo box that can change a value and hold a value. | Only this one has a menu that can open and close and show content, and has a combo box that can open and close. Only OptionalPickerConfigurationItemView can appear only sometimes. |
| [PickerConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-pickerconfigurationitemview.md) | SparkDemo | SwiftUI | 70.0 | Both are combo boxes. Both have a combo box that can change a value and hold a value. | Only this one has a menu that can open and close and show content, and has a combo box that can open and close. Only PickerConfigurationItemView can appear only sometimes. |
| [ThemeConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-themeconfigurationitemview.md) | SparkDemo | SwiftUI | 77.4 | Both are combo boxes. Both have a combo box that can change a value and hold a value. | Only this one has a menu that can open and close and show content, and has a combo box that can open and close. Only ThemeConfigurationItemView can appear only sometimes. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
