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
rhodist version: source-28849daf2d67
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

- **Right-to-left layout.** Replace the physical directional property with logical equivalents (inline-start, inline-end), which follow text direction automatically. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Design Token Compliance

- **Token resolution safety.** 1 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. _Effort: small._
- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
