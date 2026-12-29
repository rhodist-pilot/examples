---
name: SparkCard
repository: rhodist-pilot/spark-ios
source: Modules/Components/Card/Sources/Core/View/SwiftUI/SparkCard.swift
framework: SwiftUI
written or installed: written
owner: none
score: 81.18
findings:
  - accessibility tests
  - button name
  - controlled uncontrolled support
  - edge case coverage
  - input defaults
  - input naming
  - interaction tests
  - null tolerance
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkCard

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkCard
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkCard"]{0.6923, 1.0000, 0.6905, 0.7857, 0.3846, 1.0000, 1.0000, 1.0000, 0.8333, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: action (event), content (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkCard"] --> u0["SparkAwarenessCard"]
```

**Components built on SparkCard**

- [SparkAwarenessCard](sparkcomponentcard-sparkawarenesscard.md)

## Similarity

```mermaid
quadrantChart
    title SparkCard
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkCard: [0.93, 0.50] radius: 8, color: #1a7f37
    ChipView: [0.60, 0.35]
    SparkAwarenessCard: [0.55, 0.50]
    ToastAction: [0.52, 0.20]
    ToastClose: [0.48, 0.29]
    TabItemViewDeprecated: [0.47, 0.49]
    TabSingleItemDeprecated: [0.47, 0.58]
    ParentOutroTest: [0.46, 0.40]
    TooltipTriggerTeardownTest: [0.46, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ChipView](sparkcomponentchip-chipview.md) | SparkComponentChip | SwiftUI | 72.3 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only ChipView has text in a button. Not found in this one: what it is for. |
| [SparkAwarenessCard](sparkcomponentcard-sparkawarenesscard.md) | SparkComponentCard | SwiftUI | 81.2 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only SparkAwarenessCard can be hidden. Not found in either: what it is for. |
| [ToastAction](../rhodist-pilot-primitives/radix-ui-react-toast-toastaction.md) | @radix-ui/react-toast | React | 63.2 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only ToastAction has a button that can show content. Not found in either: what it is for. |
| [ToastClose](../rhodist-pilot-primitives/radix-ui-react-toast-toastclose.md) | @radix-ui/react-toast | React | 68.6 | Both can appear elsewhere on the page, and have a button that can be pressed. | Only this one can appear only sometimes. Only ToastClose has a button that can show content. Not found in either: what it is for. |
| [TabItemViewDeprecated](sparkcomponenttab-tabitemviewdeprecated.md) | SparkComponentTab | SwiftUI | 80.8 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only TabItemViewDeprecated can carry a label, and has text. Not found in this one: what it is for. |
| [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md) | SparkComponentTab | SwiftUI | 86.1 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only TabSingleItemDeprecated can carry a label, and has text. Not found in this one: what it is for. |
| [ParentOutroTest](../rhodist-pilot-bits-ui/tests-parentoutrotest.md) | tests | Svelte | 75.3 | Both can appear only sometimes, and have a button that can be pressed. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [TooltipTriggerTeardownTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerteardowntest.md) | tests | Svelte | 73.3 | Both can appear only sometimes, and have a button that can be pressed. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
