---
name: SparkAwarenessCard
repository: rhodist-pilot/spark-ios
source: Modules/Components/Card/Sources/Core/Template/AwarenessCard/View/SparkAwarenessCard.swift
framework: SwiftUI
written or installed: written
owner: none
score: 81.18
findings:
  - accessibility tests
  - edge case coverage
  - input defaults
  - input naming
  - null tolerance
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkAwarenessCard

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkAwarenessCard
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SparkAwarenessCard"]{1.0000, 0.7222, 0.7857, 0.5000, 1.0000, 1.0000, 1.0000, 0.2857, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: actionLabel (slot), descriptionLabel (slot), icon (slot), titleLabel (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["SparkCard"] --> c["SparkAwarenessCard"]
  p1["SparkHStack"] --> c
  p2["SparkVStack"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SparkAwarenessCard
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkAwarenessCard: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkCard: [0.55, 0.50]
    SparkChip: [0.51, 0.51]
    ChipView: [0.50, 0.35]
    ToastAction: [0.46, 0.20]
    FocusSentinel: [0.46, 0.39]
    TabGroup: [0.46, 0.46]
    SliderHandleUIControlDeprecated: [0.46, 0.40]
    ToastClose: [0.42, 0.29]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkCard](sparkcomponentcard-sparkcard.md) | SparkComponentCard | SwiftUI | 81.2 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only this one can be hidden. Not found in either: what it is for. |
| [SparkChip](sparkcomponentchip-sparkchip.md) | SparkComponentChip | SwiftUI | 81.5 | Both can be hidden and appear only sometimes, and have a button that can be pressed. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [ChipView](sparkcomponentchip-chipview.md) | SparkComponentChip | SwiftUI | 72.3 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only this one can be hidden. Only ChipView has text in a button. Not found in this one: what it is for. |
| [ToastAction](../rhodist-pilot-primitives/radix-ui-react-toast-toastaction.md) | @radix-ui/react-toast | React | 63.2 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only this one can be hidden. Only ToastAction has a button that can show content. Not found in either: what it is for. |
| [FocusSentinel](../rhodist-pilot-headlessui/headlessui-vue-focussentinel.md) | @headlessui/vue | Vue | 74.4 | Both can be hidden and appear only sometimes, and have a button that can be pressed. | Only this one can appear elsewhere on the page. Only FocusSentinel can show content. Not found in this one: what it is for. Not found in FocusSentinel: what it is made of. |
| [TabGroup](../rhodist-pilot-headlessui/headlessui-vue-tabgroup.md) | @headlessui/vue | Vue | 78.8 | Both can be hidden and appear only sometimes, and have a button that can be pressed. | Only this one can appear elsewhere on the page. Only TabGroup can show content. Not found in this one: what it is for. Not found in TabGroup: what it is made of. |
| [SliderHandleUIControlDeprecated](spark-sliderhandleuicontroldeprecated.md) | Spark | UIKit | 75.4 | Both can be hidden, and have a button that can be pressed. | Only this one can appear elsewhere on the page and appear only sometimes. Not found in this one: what it is for. |
| [ToastClose](../rhodist-pilot-primitives/radix-ui-react-toast-toastclose.md) | @radix-ui/react-toast | React | 68.6 | Both can appear elsewhere on the page, and have a button that can be pressed. | Only this one can be hidden and appear only sometimes. Only ToastClose has a button that can show content. Not found in either: what it is for. |
