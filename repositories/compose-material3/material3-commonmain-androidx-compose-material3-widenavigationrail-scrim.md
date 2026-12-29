---
name: Scrim
repository: compose/material3
source: commonMain/androidx/compose/material3/WideNavigationRail.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 61.24
findings:
  - component description
  - composed content
  - element access
  - error containment
  - few runtime dependencies
  - few todos
  - input documentation
  - loading state handling
  - simple functions
  - small files
  - style overrides
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Scrim

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Scrim
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["Scrim"]{1.0000, 0.8000, 0.0000, 0.4286, 0.6750, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: color, onDismissRequest, visible. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Unfinished work.** The code contains 5 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 1041 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 16 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["LaunchedEffect"] --> c["Scrim"]
```

## Similarity

```mermaid
quadrantChart
    title Scrim
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Scrim: [0.93, 0.50] radius: 8, color: #1a7f37
    AccessibleAnimationModifier: [0.30, 0.76]
    Actions: [0.30, 0.69]
    AdaptativeStackIllustrationView: [0.30, 0.83]
    BackHandler: [0.30, 0.69]
    BadgeView: [0.30, 0.90]
    BorderView: [0.30, 0.79]
    ButtonImageView: [0.30, 0.87]
    CdkStep: [0.30, 0.82]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccessibleAnimationModifier](../rhodist-pilot-spark-ios/sparkcommon-accessibleanimationmodifier.md) | SparkCommon | SwiftUI | 77.1 | Both can appear only sometimes. | Not found in either: what it is for and what it is made of. |
| [Actions](../ant-design-x/ant-design-x-actions.md) | @ant-design/x | React | 72.7 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in Actions: what it is for. |
| [AdaptativeStackIllustrationView](../rhodist-pilot-spark-ios/sparkdemo-adaptativestackillustrationview.md) | SparkDemo | SwiftUI | 81.0 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. |
| [BackHandler](../androidx-activity/activity-compose-backhandler.md) | activity-compose | Jetpack Compose | 72.9 | Both can appear only sometimes. | Not found in either: what it is for and what it is made of. |
| [BadgeView](../rhodist-pilot-spark-ios/sparkcomponentbadge-badgeview.md) | SparkComponentBadge | SwiftUI | 85.4 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. |
| [BorderView](../rhodist-pilot-spark-ios/sparkdemo-borderview.md) | SparkDemo | SwiftUI | 78.8 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. |
| [ButtonImageView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonimageview.md) | SparkComponentButton | SwiftUI | 83.1 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in ButtonImageView: what it is for. |
| [CdkStep](../angular-components/angular-cdk-cdkstep.md) | @angular/cdk | Angular | 80.4 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in CdkStep: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
