---
name: AccordionSingleTestControlled
repository: rhodist-pilot/bits-ui
source: tests/src/tests/accordion/accordion-single-test-controlled.svelte
framework: Svelte
written or installed: written
owner: none
score: 75.23
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - input documentation
  - pluralization
  - state coverage
  - style overrides
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - AccordionMultiTestControlled
  - ParentOutroTest
  - TooltipTriggerTeardownTest
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# AccordionSingleTestControlled

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AccordionSingleTestControlled
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["AccordionSingleTestControlled"]{1.0000, 1.0000, 0.8000, 0.0000, 0.8000, 1.0000, 1.0000, 1.0000, 0.0000, 0.5000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: disabled, items, value. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Accordion.Content"] --> c["AccordionSingleTestControlled"]
  p1["Accordion.Header"] --> c
  p2["Accordion.Item"] --> c
  p3["Accordion.Root"] --> c
  p4["Accordion.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title AccordionSingleTestControlled
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AccordionSingleTestControlled: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionMultiTestControlled: [0.77, 0.54]
    ParentOutroTest: [0.76, 0.50]
    TooltipTriggerTeardownTest: [0.76, 0.47]
    CollapsibleReplacementTest: [0.68, 0.41]
    ButtonMainUIView: [0.67, 0.61]
    NzTextCopy: [0.67, 0.41]
    ProgressTrackerAccessibilityUIControl: [0.67, 0.50]
    SparkUICard: [0.67, 0.56]
```

The most similar is AccordionMultiTestControlled. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionMultiTestControlled](tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both are buttons. Both can appear only sometimes and show content, and have a button that can be pressed. | — |
| [ParentOutroTest](tests-parentoutrotest.md) | tests | Svelte | 75.3 | Both are buttons. Both can appear only sometimes, and have a button that can be pressed. | Only this one can show content. |
| [TooltipTriggerTeardownTest](tests-tooltiptriggerteardowntest.md) | tests | Svelte | 73.3 | Both are buttons. Both can appear only sometimes, and have a button that can be pressed. | Only this one can show content. |
| [CollapsibleReplacementTest](tests-collapsiblereplacementtest.md) | tests | Svelte | 69.9 | Both are buttons. Both can show content, and have a button that can be pressed. | Only this one can appear only sometimes. |
| [ButtonMainUIView](../rhodist-pilot-spark-ios/spark-buttonmainuiview.md) | Spark | UIKit | 81.7 | Both are buttons. Both have a button that can be pressed. | Only this one can appear only sometimes and show content. |
| [NzTextCopy](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztextcopy.md) | ng-zorro-antd | Angular | 69.7 | Both are buttons. Both have a button that can be pressed. | Only this one can appear only sometimes and show content. |
| [ProgressTrackerAccessibilityUIControl](../rhodist-pilot-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) | Spark | UIKit | 75.4 | Both are buttons. Both have a button that can be pressed. | Only this one can appear only sometimes and show content. |
| [SparkUICard](../rhodist-pilot-spark-ios/spark-sparkuicard.md) | Spark | UIKit | 78.7 | Both are buttons. Both have a button that can be pressed. | Only this one can appear only sometimes and show content. |
