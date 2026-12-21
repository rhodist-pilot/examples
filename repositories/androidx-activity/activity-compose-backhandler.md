---
name: BackHandler
repository: androidx/activity
source: androidx/activity/compose/BackHandler.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 72.9
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - element access
  - error containment
  - few runtime dependencies
  - loading state handling
  - style overrides
  - tree shakability
very similar components: none
component version: 1.13.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# BackHandler

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BackHandler
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["BackHandler"]{1.0000, 0.7857, 0.5714, 0.3334, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 13 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["DisposableEffect"] --> c["BackHandler"]
  p1["LifecycleStartEffect"] --> c
  p2["SideEffect"] --> c
```

## Similarity

```mermaid
quadrantChart
    title BackHandler
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BackHandler: [0.93, 0.50] radius: 8, color: #1a7f37
    AccessibleAnimationModifier: [0.30, 0.57]
    Actions: [0.30, 0.50]
    AdaptativeStackIllustrationView: [0.30, 0.63]
    BadgeView: [0.30, 0.71]
    BorderView: [0.30, 0.60]
    ButtonImageView: [0.30, 0.67]
    CdkStep: [0.30, 0.63]
    CheckboxDemo: [0.30, 0.24]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccessibleAnimationModifier](../rhodist-pilot-spark-ios/sparkcommon-accessibleanimationmodifier.md) | SparkCommon | SwiftUI | 77.1 | Both can appear only sometimes. | Not found in either: what it is for and what it is made of. |
| [Actions](../ant-design-x/ant-design-x-actions.md) | @ant-design/x | React | 72.7 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in Actions: what it is for. |
| [AdaptativeStackIllustrationView](../rhodist-pilot-spark-ios/sparkdemo-adaptativestackillustrationview.md) | SparkDemo | SwiftUI | 81.0 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. |
| [BadgeView](../rhodist-pilot-spark-ios/sparkcomponentbadge-badgeview.md) | SparkComponentBadge | SwiftUI | 85.4 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. |
| [BorderView](../rhodist-pilot-spark-ios/sparkdemo-borderview.md) | SparkDemo | SwiftUI | 78.8 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. |
| [ButtonImageView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonimageview.md) | SparkComponentButton | SwiftUI | 83.1 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in ButtonImageView: what it is for. |
| [CdkStep](../angular-components/angular-cdk-cdkstep.md) | @angular/cdk | Angular | 80.4 | Both can appear only sometimes. | Not found in this one: what it is for and what it is made of. Not found in CdkStep: what it is for. |
| [CheckboxDemo](../rhodist-pilot-bits-ui/docs-checkboxdemo.md) | docs | Svelte | 57.5 | Both can appear only sometimes. | Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
