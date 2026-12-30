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
rhodist version: source-253f0ffe9790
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._
- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: expanded, onExpandedChange, onDismissRequest, dropdownLabel, modifier, popupDropdownContent. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Code Quality

- **File size.** The component is 1013 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: dropdownLabel (slot), popupDropdownContent (slot). Rename them to match. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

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
