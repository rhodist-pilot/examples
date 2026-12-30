---
name: TouchOutsideStopPropagationTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/dismissible-layer/touch-outside-stop-propagation-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 73.59
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - input documentation
  - state coverage
  - style overrides
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TouchOutsideStopPropagationTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TouchOutsideStopPropagationTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["TouchOutsideStopPropagationTest"]{1.0000, 1.0000, 0.8000, 0.0000, 0.5692, 1.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onInteractOutside. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 3 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DropdownMenu.Content"] --> c["TouchOutsideStopPropagationTest"]
  p1["DropdownMenu.Item"] --> c
  p2["DropdownMenu.Portal"] --> c
  p3["DropdownMenu.Root"] --> c
  p4["DropdownMenu.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TouchOutsideStopPropagationTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TouchOutsideStopPropagationTest: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonMainUIView: [0.74, 0.64]
    NzTextCopy: [0.74, 0.43]
    ProgressTrackerAccessibilityUIControl: [0.74, 0.53]
    SparkUICard: [0.74, 0.58]
    CollapsibleReplacementTest: [0.73, 0.44]
    ExtendedFloatingActionButton: [0.69, 0.67]
    CheckboxUIView: [0.69, 0.56]
    ClearButton: [0.69, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonMainUIView](../rhodist-pilot-spark-ios/spark-buttonmainuiview.md) | Spark | UIKit | 81.7 | Both are buttons. Both have a button that can be pressed. | — |
| [NzTextCopy](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztextcopy.md) | ng-zorro-antd | Angular | 69.7 | Both are buttons. Both have a button that can be pressed. | — |
| [ProgressTrackerAccessibilityUIControl](../rhodist-pilot-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) | Spark | UIKit | 75.4 | Both are buttons. Both have a button that can be pressed. | — |
| [SparkUICard](../rhodist-pilot-spark-ios/spark-sparkuicard.md) | Spark | UIKit | 78.7 | Both are buttons. Both have a button that can be pressed. | — |
| [CollapsibleReplacementTest](tests-collapsiblereplacementtest.md) | tests | Svelte | 69.9 | Both are buttons. Both have a button that can be pressed. | Only CollapsibleReplacementTest can show content. |
| [ExtendedFloatingActionButton](../compose-material3/material3-extendedfloatingactionbutton.md) | material3 | Jetpack Compose | 83.6 | Both are buttons. Both have a button that can be pressed. | Only ExtendedFloatingActionButton can show content, and has room for content in a button. |
| [CheckboxUIView](../rhodist-pilot-spark-ios/spark-checkboxuiview.md) | Spark | UIKit | 77.0 | Both are buttons. Both have a button that can be pressed. | Only CheckboxUIView has text in a button. |
| [ClearButton](../rhodist-pilot-spark-ios/sparkcomponentformfield-clearbutton.md) | SparkComponentFormField | SwiftUI | 77.7 | Both are buttons. Both have a button that can be pressed. | Only ClearButton has text in a button. |
