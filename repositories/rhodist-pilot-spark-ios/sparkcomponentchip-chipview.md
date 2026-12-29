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
rhodist version: source-104857db1256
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

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: action, alignment, icon, intent, theme, title, variant. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: action (event), icon (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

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
