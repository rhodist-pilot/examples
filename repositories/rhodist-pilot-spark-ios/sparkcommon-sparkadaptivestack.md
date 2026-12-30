---
name: SparkAdaptiveStack
repository: rhodist-pilot/spark-ios
source: Modules/Common/Sources/Core/View/Stack/SwiftUI/AdaptiveStack.swift
framework: SwiftUI
written or installed: written
owner: none
score: 86.83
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
rhodist version: source-253f0ffe9790
---

# SparkAdaptiveStack

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkAdaptiveStack
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SparkAdaptiveStack"]{1.0000, 0.8095, 0.7857, 0.5800, 1.0000, 1.0000, 1.0000, 0.8571, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkAdaptiveStack"] --> u0["CommonGroup"]
  c --> u1["FormFieldView"]
  c --> u2["Snackbar"]
  c --> u3["SparkSegmentedGauge"]
  c --> u4["SparkSlider"]
```

**Components built on SparkAdaptiveStack**

- [CommonGroup](sparkcomponentselectioncontrols-commongroup.md)
- [FormFieldView](sparkcomponentformfield-formfieldview.md)
- [Snackbar](sparkcomponentsnackbar-snackbar.md)
- [SparkSegmentedGauge](sparkcomponentsegmentedgauge-sparksegmentedgauge.md)
- [SparkSlider](sparkcomponentslider-sparkslider.md)

## Similarity

```mermaid
quadrantChart
    title SparkAdaptiveStack
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkAdaptiveStack: [0.93, 0.50] radius: 8, color: #1a7f37
    AccessibleAnimationModifier: [0.30, 0.34]
    Actions: [0.30, 0.26]
    AdaptativeStackIllustrationView: [0.30, 0.40]
    BackHandler: [0.30, 0.27]
    BadgeView: [0.30, 0.53]
    BorderView: [0.30, 0.37]
    ButtonImageView: [0.30, 0.44]
    CdkStep: [0.30, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccessibleAnimationModifier](sparkcommon-accessibleanimationmodifier.md) | SparkCommon | SwiftUI | 77.1 | Both can appear only sometimes. | Not found in either: what it is for and what it is made of. |
| [Actions](../ant-design-x/ant-design-x-actions.md) | @ant-design/x | React | 72.7 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in Actions: what it is for. |
| [AdaptativeStackIllustrationView](sparkdemo-adaptativestackillustrationview.md) | SparkDemo | SwiftUI | 81.0 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. |
| [BackHandler](../androidx-activity/activity-compose-backhandler.md) | activity-compose | Jetpack Compose | 72.9 | Both can appear only sometimes. | Not found in either: what it is for and what it is made of. |
| [BadgeView](sparkcomponentbadge-badgeview.md) | SparkComponentBadge | SwiftUI | 88.5 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. |
| [BorderView](sparkdemo-borderview.md) | SparkDemo | SwiftUI | 78.8 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. |
| [ButtonImageView](sparkcomponentbutton-buttonimageview.md) | SparkComponentButton | SwiftUI | 83.1 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in ButtonImageView: what it is for. |
| [CdkStep](../angular-components/angular-cdk-cdkstep.md) | @angular/cdk | Angular | 80.4 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in CdkStep: what it is for. |
