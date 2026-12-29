---
name: StatusButtonGroup
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/stepper/StepperConfigurator.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 60.94
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - error containment
  - few runtime dependencies
  - input documentation
  - loading state handling
  - small files
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# StatusButtonGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title StatusButtonGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["StatusButtonGroup"]{1.0000, 0.8000, 0.4375, 0.0000, 0.0000, 0.9725, 1.0000, 0.5000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: status, onStatusChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 2 usage examples. Add examples of common uses. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **File size.** The component is 399 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ButtonGroup"] --> c["StatusButtonGroup"]
```

## Similarity

```mermaid
quadrantChart
    title StatusButtonGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    StatusButtonGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    AccessibleIcon: [0.52, 0.76]
    Badge.Ribbon: [0.52, 0.73]
    ButtonGroup: [0.52, 0.51]
    ButtonGroupLayout: [0.52, 0.39]
    Field: [0.52, 0.69]
    NzRibbon: [0.52, 0.74]
    SupportingText: [0.52, 0.54]
    AlertDialog.Description: [0.48, 0.71]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccessibleIcon](../rhodist-pilot-primitives/radix-ui-react-accessible-icon-accessibleicon.md) | @radix-ui/react-accessible-icon | React | 76.7 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Badge.Ribbon](../rhodist-pilot-ant-design/antd-badge-ribbon.md) | antd | React | 74.5 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [ButtonGroup](spark-catalog-buttongroup.md) | spark-catalog | Jetpack Compose | 61.3 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [ButtonGroupLayout](spark-catalog-buttongrouplayout.md) | spark-catalog | Jetpack Compose | 54.3 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Field](../rhodist-pilot-known-components/fixture-feature-react-composition-field.md) | @fixture/feature-react-composition | React | 72.0 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [NzRibbon](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzribbon.md) | ng-zorro-antd | Angular | 75.6 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [SupportingText](spark-supportingtext.md) | spark | Jetpack Compose | 63.1 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both have text that can show content. | Only this one has room for content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
