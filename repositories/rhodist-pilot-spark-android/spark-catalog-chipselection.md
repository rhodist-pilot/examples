---
name: ChipSelection
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/chips/ChipsExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 58.99
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - error containment
  - few runtime dependencies
  - focus management
  - loading state handling
  - small files
  - style overrides
  - test existence
  - text overflow handling
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ChipSelection

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ChipSelection
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ChipSelection"]{0.8667, 1.0000, 0.5000, 0.6667, 0.0000, 0.0000, 0.9597, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

#### Code Quality

- **File size.** The component is 445 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ChipSelectable"] --> c["ChipSelection"]
```

## Similarity

```mermaid
quadrantChart
    title ChipSelection
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ChipSelection: [0.93, 0.50] radius: 8, color: #1a7f37
    ComponentQuickActionsMenu: [0.43, 0.58]
    ConfiguratorComponentMenu: [0.42, 0.59]
    NavigationRailItem: [0.33, 0.97]
    SparkNavigationRailItem: [0.33, 0.91]
    ConfiguredPopover: [0.30, 0.53]
    Snackbar: [0.29, 0.97]
    SparkSnackbar: [0.29, 0.93]
    DisplayModeToggleButton: [0.29, 0.73]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComponentQuickActionsMenu](spark-catalog-componentquickactionsmenu.md) | spark-catalog | Jetpack Compose | 64.0 | Both can be pressed, have a menu that can open and close, and have an image that can show an image or media and carry a label. | Only this one can be selected, be disabled and appear only sometimes. Only ComponentQuickActionsMenu has an image in a menu item, a menu item in a menu and text in a menu item. Not found in this one: what it is for. |
| [ConfiguratorComponentMenu](spark-catalog-configuratorcomponentmenu.md) | spark-catalog | Jetpack Compose | 64.1 | Both can be pressed, have a menu that can open and close, and have an image that can show an image or media and carry a label. | Only this one can be selected, be disabled and appear only sometimes. Only ConfiguratorComponentMenu has a separator in a menu, an image in a menu item and a menu item in a menu. Not found in this one: what it is for. |
| [NavigationRailItem](spark-navigationrailitem.md) | spark | Jetpack Compose | 88.5 | Both can be selected and be disabled, and have an image that can show an image or media and carry a label. | Only this one can appear only sometimes, and has a menu that can open and close. Only NavigationRailItem has an image in a tab. Not found in this one: what it is for. |
| [SparkNavigationRailItem](spark-sparknavigationrailitem.md) | spark | Jetpack Compose | 83.6 | Both can be selected and be disabled, and have an image that can show an image or media and carry a label. | Only this one can appear only sometimes, and has a menu that can open and close. Only SparkNavigationRailItem has an image in a tab. Not found in this one: what it is for. |
| [ConfiguredPopover](spark-catalog-configuredpopover.md) | spark-catalog | Jetpack Compose | 61.0 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only this one can be selected, and has a menu that can open and close. Only ConfiguredPopover has text in a tooltip. Not found in either: what it is for. |
| [Snackbar](spark-snackbar.md) | spark | Jetpack Compose | 90.3 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only this one can be selected, and has a menu that can open and close. Only Snackbar has a progress bar in a button, an image in a button and text in a button. Not found in either: what it is for. |
| [SparkSnackbar](spark-sparksnackbar.md) | spark | Jetpack Compose | 84.6 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only this one can be selected, and has a menu that can open and close. Only SparkSnackbar has a progress bar in a button, an image in a button and text in a button. Not found in either: what it is for. |
| [DisplayModeToggleButton](../compose-material3/material3-displaymodetogglebutton.md) | material3 | Jetpack Compose | 72.7 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only this one can be selected, and has a menu that can open and close. Only DisplayModeToggleButton has text in a tooltip and an image in a button. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
