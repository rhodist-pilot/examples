---
name: ProgressTrackerIndicatorView
repository: rhodist-pilot/spark-ios
source: Modules/Components/ProgressTracker/Sources/Core/View/SwiftUI/ProgressTrackerIndicatorView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 77.98
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - style overrides
  - text overflow handling
  - translatable text
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ProgressTrackerIndicatorView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ProgressTrackerIndicatorView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["ProgressTrackerIndicatorView"]{1.0000, 1.0000, 0.4000, 0.5400, 1.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["ProgressTrackerIndicatorView"] --> u0["ProgressTrackerHorizontalView"]
  c --> u1["ProgressTrackerVerticalView"]
```

**Components built on ProgressTrackerIndicatorView**

- [ProgressTrackerHorizontalView](sparkcomponentprogresstracker-progresstrackerhorizontalview.md)
- [ProgressTrackerVerticalView](sparkcomponentprogresstracker-progresstrackerverticalview.md)

## Similarity

```mermaid
quadrantChart
    title ProgressTrackerIndicatorView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ProgressTrackerIndicatorView: [0.93, 0.50] radius: 8, color: #1a7f37
    BadgeView: [0.37, 0.62]
    ComboboxDemo: [0.37, 0.10]
    ComboboxDemoAutoScrollDelay: [0.37, 0.10]
    ComboboxDemoTransition: [0.37, 0.10]
    ContextMenuDemoTransition: [0.37, 0.16]
    DatePickerTitle: [0.37, 0.49]
    DateRangePickerTitle: [0.37, 0.49]
    DropdownMenuDemo: [0.37, 0.16]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BadgeView](sparkcomponentbadge-badgeview.md) | SparkComponentBadge | SwiftUI | 85.4 | Both can appear only sometimes, and have text. | Not found in this one: what it is for. |
| [ComboboxDemo](../rhodist-pilot-bits-ui/docs-comboboxdemo.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text. | Not found in either: what it is for. |
| [ComboboxDemoAutoScrollDelay](../rhodist-pilot-bits-ui/docs-comboboxdemoautoscrolldelay.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text. | Not found in either: what it is for. |
| [ComboboxDemoTransition](../rhodist-pilot-bits-ui/docs-comboboxdemotransition.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text. | Not found in either: what it is for. |
| [ContextMenuDemoTransition](../rhodist-pilot-bits-ui/docs-contextmenudemotransition.md) | docs | Svelte | 57.5 | Both can appear only sometimes, and have text. | Not found in either: what it is for. |
| [DatePickerTitle](../compose-material3/material3-datepickertitle.md) | material3 | Jetpack Compose | 77.3 | Both can appear only sometimes, and have text. | Not found in this one: what it is for. |
| [DateRangePickerTitle](../compose-material3/material3-daterangepickertitle.md) | material3 | Jetpack Compose | 77.6 | Both can appear only sometimes, and have text. | Not found in this one: what it is for. |
| [DropdownMenuDemo](../rhodist-pilot-bits-ui/docs-dropdownmenudemo.md) | docs | Svelte | 57.5 | Both can appear only sometimes, and have text. | Not found in either: what it is for. |
