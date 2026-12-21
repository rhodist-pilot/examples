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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: component, expanded, onDismissRequest. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Code Quality

- **File size.** The component is 676 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Dead code.** Remove the 2 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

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
