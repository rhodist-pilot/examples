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
rhodist version: source-28849daf2d67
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

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

#### Code Quality

- **File size.** The component is 445 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
