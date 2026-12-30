---
name: NavProgressBar
repository: rhodist-pilot/ng-zorro-antd
source: scripts/site/doc/app/nav-progress-bar/nav-progress-bar.component.ts
framework: Angular
written or installed: written
owner: none
score: 57.38
findings:
  - color tokens
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - import hygiene
  - rtl layout awareness
  - state coverage
  - test existence
  - theme compatibility
  - token resolution safety
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0-NOT-USED
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NavProgressBar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavProgressBar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["NavProgressBar"]{0.5467, 1.0000, 0.1000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Right-to-left layout.** The layout has 1 style fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Design Token Compliance

- **Token fallbacks.** The styles have 1 design token reference with no fallback, so a renamed or removed token could show the wrong style. Add a fallback value for each one, or use references the build checks. _Effort: small._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NavProgressBar"] --> u0["App"]
```

**Components built on NavProgressBar**

- [App](ng-zorro-antd-app.md)

## Similarity

```mermaid
quadrantChart
    title NavProgressBar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavProgressBar: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTreeIndent: [0.45, 0.73]
    SegmentedGaugeSegmentUIView: [0.45, 0.92]
    SparkIcon: [0.45, 0.95]
    SparkSpinner: [0.45, 0.97]
    SparkUIProgressBar: [0.45, 0.97]
    Wave: [0.45, 0.72]
    AlertDialog.Overlay: [0.44, 0.79]
    Avatar.Placeholder: [0.44, 0.90]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTreeIndent](ng-zorro-antd-nztreeindent.md) | ng-zorro-antd | Angular | 71.1 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [SegmentedGaugeSegmentUIView](../rhodist-pilot-spark-ios/spark-segmentedgaugesegmentuiview.md) | Spark | UIKit | 82.9 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [SparkIcon](../rhodist-pilot-spark-ios/sparkcomponenticon-sparkicon.md) | SparkComponentIcon | SwiftUI | 84.6 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [SparkSpinner](../rhodist-pilot-spark-ios/sparkcomponentspinner-sparkspinner.md) | SparkComponentSpinner | SwiftUI | 86.7 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [SparkUIProgressBar](../rhodist-pilot-spark-ios/spark-sparkuiprogressbar.md) | Spark | UIKit | 88.9 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [Wave](../rhodist-pilot-naive-ui/naive-ui-wave.md) | naive-ui | Vue | 70.8 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [AlertDialog.Overlay](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-overlay.md) | @spark-ui/components | React | 74.6 | Both can be hidden. | Only AlertDialog.Overlay can show content. Not found in either: what it is for and what it is made of. |
| [Avatar.Placeholder](../rhodist-pilot-spark-web/spark-ui-components-avatar-placeholder.md) | @spark-ui/components | React | 81.1 | Both can be hidden. | Only Avatar.Placeholder can show content. Not found in either: what it is for and what it is made of. |
