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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled, items, value. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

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
