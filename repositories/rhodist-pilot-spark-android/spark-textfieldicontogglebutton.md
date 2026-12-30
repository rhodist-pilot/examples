---
name: TextFieldIconToggleButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 87.22
findings:
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - form field name
  - input documentation
  - small files
  - tree shakability
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TextFieldIconToggleButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextFieldIconToggleButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["TextFieldIconToggleButton"]{0.8261, 1.0000, 0.9375, 0.6875, 0.8923, 0.3334, 0.9645, 1.0000, 1.0000, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: checked, onCheckedChange, unCheckedIcon, checkedIcon, contentDescription, modifier, enabled, colors, interactionSource. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Code Quality

- **File size.** The component is 428 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["TextFieldIconToggleButton"] --> u0["TextFieldWithIconToggleButton"]
```

**Components built on TextFieldIconToggleButton**

- [TextFieldWithIconToggleButton](spark-catalog-textfieldwithicontogglebutton.md)

## Similarity

```mermaid
quadrantChart
    title TextFieldIconToggleButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextFieldIconToggleButton: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkSwitch: [0.64, 0.42]
    Standalone: [0.64, 0.58]
    Switch: [0.64, 0.58]
    SwitchPair: [0.64, 0.12]
    SwitchLabelled: [0.62, 0.56]
    ConfiguredSwitch: [0.57, 0.17]
    IconToggleButton: [0.57, 0.49]
    TextFieldWithIconToggleButton: [0.52, 0.03]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkSwitch](spark-sparkswitch.md) | spark | Jetpack Compose | 82.4 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has an image that can show an image or media and carry a label, and has an image in a switch. |
| [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) | spark | Jetpack Compose | 91.9 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has an image that can show an image or media and carry a label, and has an image in a switch. |
| [Switch](spark-switch.md) | spark | Jetpack Compose | 92.2 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has an image that can show an image or media and carry a label, and has an image in a switch. |
| [SwitchPair](spark-catalog-switchpair.md) | spark-catalog | Jetpack Compose | 64.4 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has an image that can show an image or media and carry a label, and has an image in a switch. |
| [SwitchLabelled](spark-switchlabelled.md) | spark | Jetpack Compose | 91.0 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has an image that can show an image or media and carry a label, and has an image in a switch. Only SwitchLabelled can show content, and has room for content. |
| [ConfiguredSwitch](spark-catalog-configuredswitch.md) | spark-catalog | Jetpack Compose | 67.4 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has an image that can show an image or media and carry a label, and has an image in a switch. Only ConfiguredSwitch can appear only sometimes, and has text that can show content. |
| [IconToggleButton](spark-icontogglebutton.md) | spark | Jetpack Compose | 86.5 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has an image that can show an image or media and carry a label, and has an image in a switch. Only IconToggleButton has a switch that can show content, and has room for content in a switch. |
| [TextFieldWithIconToggleButton](spark-catalog-textfieldwithicontogglebutton.md) | spark-catalog | Jetpack Compose | 56.5 | Both have a switch that can be disabled, change a value and be on or off, and have an image that can show an image or media. | This one is a switch and TextFieldWithIconToggleButton is a text field. Only TextFieldWithIconToggleButton has a text field that can change a value and hold a value, and has a switch in a text field. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
