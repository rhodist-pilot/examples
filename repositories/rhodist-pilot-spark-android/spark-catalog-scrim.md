---
name: Scrim
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/Backdrop.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 51.46
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - error containment
  - few runtime dependencies
  - few todos
  - input documentation
  - loading state handling
  - no dead code
  - simple functions
  - small files
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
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
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Scrim"]{1.0000, 0.8000, 0.0714, 0.0000, 0.0000, 0.8186, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: color, onDismiss, visible. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Unused code.** The component contains 2 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._
- **File size.** The component is 473 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Scrim"] --> u0["BackdropScaffold"]
```

**Components built on Scrim**

- [BackdropScaffold](spark-catalog-backdropscaffold.md)

## Similarity

```mermaid
quadrantChart
    title Scrim
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Scrim: [0.93, 0.50] radius: 8, color: #1a7f37
    AccessibleAnimationModifier: [0.30, 0.93]
    Actions: [0.30, 0.85]
    AdaptativeStackIllustrationView: [0.30, 0.97]
    BackHandler: [0.30, 0.86]
    BadgeView: [0.30, 0.97]
    BorderView: [0.30, 0.96]
    ButtonImageView: [0.30, 0.97]
    CdkStep: [0.30, 0.97]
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

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
