---
name: ComponentQuickActionsMenu
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/component/Component.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 63.96
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few runtime dependencies
  - focus management
  - input documentation
  - no dead code
  - small files
  - style overrides
  - test existence
  - text overflow handling
  - usage guidance
very similar components:
  - ConfiguratorComponentMenu
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ComponentQuickActionsMenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComponentQuickActionsMenu
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["ComponentQuickActionsMenu"]{0.8667, 1.0000, 0.6667, 0.5000, 0.0000, 0.0000, 0.8289, 1.0000, 0.6667, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: component, expanded, onDismissRequest. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Code Quality

- **File size.** The component is 676 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unused code.** The component contains 2 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ComponentQuickActionsMenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComponentQuickActionsMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfiguratorComponentMenu: [0.86, 0.50]
    ChipSelection: [0.43, 0.42]
    DropdownMenu: [0.40, 0.56]
    NSubmenu: [0.35, 0.58]
    IconButton · spark: [0.32, 0.79]
    IconButton · spark: [0.28, 0.79]
    InputStepperButton: [0.28, 0.69]
    PreviewFileClearButton: [0.28, 0.71]
```

The most similar is ConfiguratorComponentMenu. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ConfiguratorComponentMenu](spark-catalog-configuratorcomponentmenu.md) | spark-catalog | Jetpack Compose | 64.1 | Both are menus. Both have a menu that can open and close, have a menu item that can be pressed, and have an image that can show an image or media and carry a label. | Only ConfiguratorComponentMenu has a separator in a menu. |
| [ChipSelection](spark-catalog-chipselection.md) | spark-catalog | Jetpack Compose | 59.0 | Both can be pressed, have a menu that can open and close, and have an image that can show an image or media and carry a label. | Only this one has an image in a menu item, a menu item in a menu and text in a menu item. Only ChipSelection can be selected, be disabled and appear only sometimes. Not found in ChipSelection: what it is for. |
| [DropdownMenu](spark-dropdownmenu.md) | spark | Jetpack Compose | 67.4 | Both are menus. Both have a menu that can open and close. | Only this one has a menu item that can be pressed, and has an image that can show an image or media and carry a label. |
| [NSubmenu](../rhodist-pilot-naive-ui/naive-ui-nsubmenu.md) | naive-ui | Vue | 69.0 | Both are menus. Both can carry a label and be pressed, have a menu that can open and close, and have a menu item in a menu. | Only this one has an image that can show an image or media and carry a label. Only NSubmenu can work in a form, has a menu that can show content, and has text that can be disabled. |
| [IconButton · spark](spark-adevinta-spark-components-image-avataraddonscope-d2f8bf03-iconbutton.md) | spark | Jetpack Compose | 81.6 | Both can be pressed, and have an image that can show an image or media and carry a label. | Only this one has a menu that can open and close, and has a menu item in a menu and text in a menu item. Not found in IconButton · spark: what it is for. |
| [IconButton · spark](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) | spark | Jetpack Compose | 81.1 | Both can be pressed, and have an image that can show an image or media and carry a label. | Only this one has a menu that can open and close, and has a menu item in a menu and text in a menu item. Only IconButton · spark can be disabled. Not found in IconButton · spark: what it is for. |
| [InputStepperButton](spark-inputstepperbutton.md) | spark | Jetpack Compose | 75.3 | Both can be pressed, and have an image that can show an image or media and carry a label. | Only this one has a menu that can open and close, and has a menu item in a menu and text in a menu item. Only InputStepperButton can be disabled. Not found in InputStepperButton: what it is for. |
| [PreviewFileClearButton](spark-previewfileclearbutton.md) | spark | Jetpack Compose | 76.4 | Both can be pressed, and have an image that can show an image or media and carry a label. | Only this one has a menu that can open and close, and has a menu item in a menu and text in a menu item. Only PreviewFileClearButton can be disabled. Not found in PreviewFileClearButton: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
