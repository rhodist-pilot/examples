---
name: Wave
repository: rhodist-pilot/naive-ui
source: src/_internal/wave/src/Wave.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 70.84
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - ssr compatibility
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Wave

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Wave
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Wave"]{1.0000, 1.0000, 1.0000, 0.0714, 0.0000, 0.5000, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: clsPrefix. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 20.2 KB of code from outside its repository, mostly from css-render, @css-render/plugin-bem, @emotion/hash. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Wave"] --> u0["Badge"]
  c --> u1["NButton"]
  c --> u2["XButton"]
```

**Components built on Wave**

- [Badge](naive-ui-badge.md)
- [NButton](naive-ui-nbutton.md)
- [XButton](naive-ui-xbutton.md)

## Similarity

```mermaid
quadrantChart
    title Wave
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Wave: [0.93, 0.50] radius: 8, color: #1a7f37
    NavProgressBar: [0.45, 0.28]
    NzTreeIndent: [0.45, 0.51]
    SegmentedGaugeSegmentUIView: [0.45, 0.70]
    SparkIcon: [0.45, 0.73]
    SparkSpinner: [0.45, 0.76]
    SparkUIProgressBar: [0.45, 0.80]
    AlertDialog.Overlay: [0.44, 0.56]
    Avatar.Placeholder: [0.44, 0.67]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavProgressBar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-navprogressbar.md) | ng-zorro-antd | Angular | 57.4 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [NzTreeIndent](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztreeindent.md) | ng-zorro-antd | Angular | 71.1 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [SegmentedGaugeSegmentUIView](../rhodist-pilot-spark-ios/spark-segmentedgaugesegmentuiview.md) | Spark | UIKit | 82.9 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [SparkIcon](../rhodist-pilot-spark-ios/sparkcomponenticon-sparkicon.md) | SparkComponentIcon | SwiftUI | 84.6 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [SparkSpinner](../rhodist-pilot-spark-ios/sparkcomponentspinner-sparkspinner.md) | SparkComponentSpinner | SwiftUI | 86.7 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [SparkUIProgressBar](../rhodist-pilot-spark-ios/spark-sparkuiprogressbar.md) | Spark | UIKit | 88.9 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [AlertDialog.Overlay](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-overlay.md) | @spark-ui/components | React | 74.6 | Both can be hidden. | Only AlertDialog.Overlay can show content. Not found in either: what it is for and what it is made of. |
| [Avatar.Placeholder](../rhodist-pilot-spark-web/spark-ui-components-avatar-placeholder.md) | @spark-ui/components | React | 81.1 | Both can be hidden. | Only Avatar.Placeholder can show content. Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
