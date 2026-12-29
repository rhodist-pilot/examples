---
name: CollapsibleReplacementTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/collapsible/collapsible-replacement-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 69.93
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - state coverage
  - style overrides
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CollapsibleReplacementTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CollapsibleReplacementTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["CollapsibleReplacementTest"]{1.0000, 1.0000, 0.5000, 0.0000, 0.5385, 1.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Collapsible.Content"] --> c["CollapsibleReplacementTest"]
  p1["Collapsible.Root"] --> c
```

## Similarity

```mermaid
quadrantChart
    title CollapsibleReplacementTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CollapsibleReplacementTest: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonMainUIView: [0.73, 0.70]
    NzTextCopy: [0.73, 0.50]
    ProgressTrackerAccessibilityUIControl: [0.73, 0.59]
    SparkUICard: [0.73, 0.65]
    TouchOutsideStopPropagationTest: [0.73, 0.56]
    ExtendedFloatingActionButton: [0.71, 0.73]
    AccordionMultiTestControlled: [0.68, 0.63]
    AccordionSingleTestControlled: [0.68, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonMainUIView](../rhodist-pilot-spark-ios/spark-buttonmainuiview.md) | Spark | UIKit | 81.7 | Both are buttons. Both have a button that can be pressed. | Only this one can show content. |
| [NzTextCopy](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztextcopy.md) | ng-zorro-antd | Angular | 69.7 | Both are buttons. Both have a button that can be pressed. | Only this one can show content. |
| [ProgressTrackerAccessibilityUIControl](../rhodist-pilot-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) | Spark | UIKit | 75.4 | Both are buttons. Both have a button that can be pressed. | Only this one can show content. |
| [SparkUICard](../rhodist-pilot-spark-ios/spark-sparkuicard.md) | Spark | UIKit | 78.7 | Both are buttons. Both have a button that can be pressed. | Only this one can show content. |
| [TouchOutsideStopPropagationTest](tests-touchoutsidestoppropagationtest.md) | tests | Svelte | 73.6 | Both are buttons. Both have a button that can be pressed. | Only this one can show content. |
| [ExtendedFloatingActionButton](../compose-material3/material3-extendedfloatingactionbutton.md) | material3 | Jetpack Compose | 83.6 | Both are buttons. Both can show content, and have a button that can be pressed. | Only ExtendedFloatingActionButton has room for content in a button. |
| [AccordionMultiTestControlled](tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both are buttons. Both can show content, and have a button that can be pressed. | Only AccordionMultiTestControlled can appear only sometimes. |
| [AccordionSingleTestControlled](tests-accordionsingletestcontrolled.md) | tests | Svelte | 75.2 | Both are buttons. Both can show content, and have a button that can be pressed. | Only AccordionSingleTestControlled can appear only sometimes. |
