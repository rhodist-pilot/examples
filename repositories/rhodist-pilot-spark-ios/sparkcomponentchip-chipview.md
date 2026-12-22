---
name: ChipView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Chip/Sources/Core/View/Deprecated/ChipView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 72.29
findings:
  - accessibility tests
  - button name
  - composed content
  - edge case coverage
  - input defaults
  - input documentation
  - input naming
  - interaction tests
  - null tolerance
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ChipView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ChipView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ChipView"]{0.6923, 1.0000, 0.7500, 0.5000, 0.4154, 1.0000, 1.0000, 1.0000, 0.0000, 0.3333, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: action, alignment, icon, intent, theme, title, variant. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: action (event), icon (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title ChipView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ChipView: [0.93, 0.50] radius: 8, color: #1a7f37
    TabItemViewDeprecated: [0.66, 0.64]
    TabSingleItemDeprecated: [0.66, 0.73]
    SparkCard: [0.60, 0.65]
    CheckboxUIView: [0.57, 0.58]
    ClearButton: [0.57, 0.59]
    ParentOutroTest: [0.56, 0.55]
    TooltipTriggerTeardownTest: [0.56, 0.52]
    AccordionMultiTestControlled: [0.56, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabItemViewDeprecated](sparkcomponenttab-tabitemviewdeprecated.md) | SparkComponentTab | SwiftUI | 80.8 | Both are buttons. Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only TabItemViewDeprecated can carry a label. |
| [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md) | SparkComponentTab | SwiftUI | 86.1 | Both are buttons. Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only TabSingleItemDeprecated can carry a label. |
| [SparkCard](sparkcomponentcard-sparkcard.md) | SparkComponentCard | SwiftUI | 81.2 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only this one has text in a button. Not found in SparkCard: what it is for. |
| [CheckboxUIView](spark-checkboxuiview.md) | Spark | UIKit | 77.0 | Both are buttons. Both have a button that can be pressed, and have text in a button. | Only this one can appear elsewhere on the page and appear only sometimes. |
| [ClearButton](sparkcomponentformfield-clearbutton.md) | SparkComponentFormField | SwiftUI | 77.7 | Both are buttons. Both have a button that can be pressed, and have text in a button. | Only this one can appear elsewhere on the page and appear only sometimes. |
| [ParentOutroTest](../rhodist-pilot-bits-ui/tests-parentoutrotest.md) | tests | Svelte | 75.3 | Both are buttons. Both can appear only sometimes, and have a button that can be pressed. | Only this one can appear elsewhere on the page, and has text in a button. |
| [TooltipTriggerTeardownTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerteardowntest.md) | tests | Svelte | 73.3 | Both are buttons. Both can appear only sometimes, and have a button that can be pressed. | Only this one can appear elsewhere on the page, and has text in a button. |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both are buttons. Both can appear only sometimes, and have a button that can be pressed. | Only this one can appear elsewhere on the page, and has text in a button. Only AccordionMultiTestControlled can show content. |
