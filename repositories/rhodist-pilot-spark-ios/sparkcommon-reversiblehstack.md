---
name: ReversibleHStack
repository: rhodist-pilot/spark-ios
source: Modules/Common/Sources/Core/View/Stack/SwiftUI/ReversibleHStack.swift
framework: SwiftUI
written or installed: written
owner: none
score: 82.82
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - input documentation
  - input naming
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ReversibleHStack

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ReversibleHStack
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ReversibleHStack"]{1.0000, 0.8333, 0.3571, 0.5800, 1.0000, 1.0000, 1.0000, 1.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: content1, content2, spacing. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content1 (slot), content2 (slot). _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["SparkHStack"] --> c["ReversibleHStack"]
  c --> u0["SparkChip"]
```

**Components built on ReversibleHStack**

- [SparkChip](sparkcomponentchip-sparkchip.md)

## Similarity

```mermaid
quadrantChart
    title ReversibleHStack
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ReversibleHStack: [0.93, 0.50] radius: 8, color: #1a7f37
    AccessibleAnimationModifier: [0.30, 0.40]
    Actions: [0.30, 0.33]
    AdaptativeStackIllustrationView: [0.30, 0.47]
    BackHandler: [0.30, 0.33]
    BadgeView: [0.30, 0.54]
    BorderView: [0.30, 0.43]
    ButtonImageView: [0.30, 0.51]
    CdkStep: [0.30, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccessibleAnimationModifier](sparkcommon-accessibleanimationmodifier.md) | SparkCommon | SwiftUI | 77.1 | Both can appear only sometimes. | Not found in either: what it is for and what it is made of. |
| [Actions](../ant-design-x/ant-design-x-actions.md) | @ant-design/x | React | 72.7 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in Actions: what it is for. |
| [AdaptativeStackIllustrationView](sparkdemo-adaptativestackillustrationview.md) | SparkDemo | SwiftUI | 81.0 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. |
| [BackHandler](../androidx-activity/activity-compose-backhandler.md) | activity-compose | Jetpack Compose | 72.9 | Both can appear only sometimes. | Not found in either: what it is for and what it is made of. |
| [BadgeView](sparkcomponentbadge-badgeview.md) | SparkComponentBadge | SwiftUI | 85.4 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. |
| [BorderView](sparkdemo-borderview.md) | SparkDemo | SwiftUI | 78.8 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. |
| [ButtonImageView](sparkcomponentbutton-buttonimageview.md) | SparkComponentButton | SwiftUI | 83.1 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in ButtonImageView: what it is for. |
| [CdkStep](../angular-components/angular-cdk-cdkstep.md) | @angular/cdk | Angular | 80.4 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in CdkStep: what it is for. |
