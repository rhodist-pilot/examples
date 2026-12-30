---
name: SwitchView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Switch/Sources/Core/View/SwiftUI/SwitchView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 67.6
findings:
  - accessibility tests
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - empty state handling
  - error containment
  - interaction tests
  - keyboard operability
  - no dead code
  - pluralization
  - semantic elements
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SwitchView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SwitchView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SwitchView"]{0.3333, 1.0000, 0.9000, 0.5714, 0.3846, 1.0000, 0.9667, 1.0000, 0.6667, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Code Quality

- **Unused code.** The component contains 1 piece of code that can never run or that nothing uses. Remove it. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title SwitchView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SwitchView: [0.93, 0.50] radius: 8, color: #1a7f37
    ElevationView: [0.50, 0.75]
    SparkSegmentedControl: [0.36, 0.76]
    DropShadowView: [0.34, 0.69]
    ProgressTrackerVerticalView: [0.31, 0.57]
    TextLinkView: [0.29, 0.77]
    BorderView: [0.29, 0.69]
    LayoutView: [0.29, 0.75]
    ProgressTrackerHorizontalView: [0.29, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ElevationView](sparkdemo-elevationview.md) | SparkDemo | SwiftUI | 82.7 | Both are lists. Both can appear only sometimes, have text that can set how many lines it shows, and have text in a list and a list. | Only this one can describe its value in words, be disabled and be hidden. |
| [SparkSegmentedControl](sparkcomponentsegmentedcontrol-sparksegmentedcontrol.md) | SparkComponentSegmentedControl | SwiftUI | 83.3 | Both are lists. Both can describe its value in words, be disabled, be pressed and appear only sometimes. | Only this one can be hidden, has text that can set how many lines it shows, and has text in a list. Only SparkSegmentedControl can open a popup and appear elsewhere on the page. |
| [DropShadowView](sparkdemo-dropshadowview.md) | SparkDemo | SwiftUI | 78.8 | Both can appear only sometimes, have text that can set how many lines it shows, and have text in a list and a list. | This one is a list and DropShadowView is a region. Only this one can describe its value in words, be disabled and be hidden. |
| [ProgressTrackerVerticalView](sparkcomponentprogresstracker-progresstrackerverticalview.md) | SparkComponentProgressTracker | SwiftUI | 72.0 | Both are lists. Both can be disabled and appear only sometimes, and have a list and text. | Only this one can describe its value in words and be hidden, and has text that can set how many lines it shows. |
| [TextLinkView](sparkcomponenttextlink-textlinkview.md) | SparkComponentTextLink | SwiftUI | 83.5 | Both can be pressed and appear only sometimes, and have text that can set how many lines it shows. | This one is a list and TextLinkView is a button. Only this one can describe its value in words, be disabled and be hidden. Only TextLinkView has text in a button. |
| [BorderView](sparkdemo-borderview.md) | SparkDemo | SwiftUI | 78.8 | Both are lists. Both can appear only sometimes, and have text in a list and a list. | Only this one can describe its value in words and be disabled, and has text that can set how many lines it shows. |
| [LayoutView](sparkdemo-layoutview.md) | SparkDemo | SwiftUI | 82.7 | Both are lists. Both can appear only sometimes, and have text in a list and a list. | Only this one can describe its value in words and be disabled, and has text that can set how many lines it shows. |
| [ProgressTrackerHorizontalView](sparkcomponentprogresstracker-progresstrackerhorizontalview.md) | SparkComponentProgressTracker | SwiftUI | 71.7 | Both are lists. Both can appear only sometimes, and have text in a list and a list. | Only this one can describe its value in words and be disabled, and has text that can set how many lines it shows. |
