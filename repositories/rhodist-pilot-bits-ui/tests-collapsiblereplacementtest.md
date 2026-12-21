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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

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
