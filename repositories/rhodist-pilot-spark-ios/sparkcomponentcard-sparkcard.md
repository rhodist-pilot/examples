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
rhodist version: source-42e1f44fabbe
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

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: action (event), content (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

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
    ToastClose: [0.48, 0.27]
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
| [ToastClose](../rhodist-pilot-primitives/radix-ui-react-toast-toastclose.md) | @radix-ui/react-toast | React | 67.3 | Both can appear elsewhere on the page, and have a button that can be pressed. | Only this one can appear only sometimes. Only ToastClose has a button that can show content. Not found in either: what it is for. |
| [TabItemViewDeprecated](sparkcomponenttab-tabitemviewdeprecated.md) | SparkComponentTab | SwiftUI | 80.8 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only TabItemViewDeprecated can carry a label, and has text. Not found in this one: what it is for. |
| [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md) | SparkComponentTab | SwiftUI | 86.1 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only TabSingleItemDeprecated can carry a label, and has text. Not found in this one: what it is for. |
| [ParentOutroTest](../rhodist-pilot-bits-ui/tests-parentoutrotest.md) | tests | Svelte | 75.3 | Both can appear only sometimes, and have a button that can be pressed. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [TooltipTriggerTeardownTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerteardowntest.md) | tests | Svelte | 73.3 | Both can appear only sometimes, and have a button that can be pressed. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
