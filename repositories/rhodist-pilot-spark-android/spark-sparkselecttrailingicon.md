---
name: SparkSelectTrailingIcon
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/textfields/Dropdown.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 79.81
findings:
  - button name
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - error containment
  - few runtime dependencies
  - input documentation
  - loading state handling
  - small files
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkSelectTrailingIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkSelectTrailingIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkSelectTrailingIcon"]{0.7647, 1.0000, 0.8571, 0.4583, 0.8923, 0.3334, 0.9208, 1.0000, 0.5000, 0.7500, 1.0000, 1.0000}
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

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, onClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **File size.** The component is 585 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkSelectTrailingIcon"] --> u0["Dropdown"]
  c --> u1["MultiChoiceDropdown"]
  c --> u2["SelectTextField"]
  c --> u3["SingleChoiceDropdown"]
  c --> u4["TextFieldWithDropdown"]
```

**Components built on SparkSelectTrailingIcon**

- [Dropdown](spark-com-adevinta-spark-components-textfields-dropdown-355f2820-dropdown.md)
- [MultiChoiceDropdown](spark-multichoicedropdown.md)
- [SelectTextField](spark-selecttextfield.md)
- [SingleChoiceDropdown](spark-singlechoicedropdown.md)
- [TextFieldWithDropdown](spark-catalog-textfieldwithdropdown.md)

## Similarity

```mermaid
quadrantChart
    title SparkSelectTrailingIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkSelectTrailingIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    UpNavigationIcon: [0.66, 0.50]
    RatingStar: [0.60, 0.59]
    DismissIcon: [0.58, 0.41]
    CloseIconButton: [0.58, 0.42]
    DisplayModeToggle: [0.58, 0.60]
    ActiveIcon: [0.56, 0.29]
    AppIcon: [0.56, 0.03]
    Icon: [0.56, 0.67]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [UpNavigationIcon](spark-upnavigationicon.md) | spark | Jetpack Compose | 80.0 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | This one is an image and UpNavigationIcon is a button. Only this one can appear only sometimes. |
| [RatingStar](spark-ratingstar.md) | spark | Jetpack Compose | 85.3 | Both are images. Both can appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one has a button that can be pressed, and has an image in a button. |
| [DismissIcon](spark-dismissicon.md) | spark | Jetpack Compose | 74.7 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one can appear only sometimes, and has an image. Only DismissIcon has text in a tooltip, a tooltip and room for content. Not found in DismissIcon: what it is for. |
| [CloseIconButton](spark-com-adevinta-spark-components-dialog-modalscaffold-f93cdaf2-closeiconbutton.md) | spark | Jetpack Compose | 75.0 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | This one is an image and CloseIconButton is a button. Only this one can appear only sometimes. Only CloseIconButton can appear elsewhere on the page. |
| [DisplayModeToggle](../compose-material3/material3-displaymodetoggle.md) | material3 | Jetpack Compose | 85.8 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | This one is an image and DisplayModeToggle is a button. Only this one can appear only sometimes. Only DisplayModeToggle can appear elsewhere on the page. |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both are images. Both have an image that can show an image or media and carry a label. | Only this one can appear only sometimes, has a button that can be pressed, and has an image in a button. |
| [AppIcon](spark-catalog-appicon.md) | spark-catalog | Jetpack Compose | 48.8 | Both are images. Both have an image that can show an image or media and carry a label. | Only this one can appear only sometimes, has a button that can be pressed, and has an image in a button. |
| [Icon](../compose-material3/material3-commonmain-androidx-compose-material3-icon-icon.md) | material3 | Jetpack Compose | 90.1 | Both are images. Both have an image that can show an image or media and carry a label. | Only this one can appear only sometimes, has a button that can be pressed, and has an image in a button. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
