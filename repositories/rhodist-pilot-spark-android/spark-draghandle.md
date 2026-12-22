---
name: DragHandle
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/handle/DragHandle.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 80.47
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - rtl layout awareness
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# DragHandle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DragHandle
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["DragHandle"]{1.0000, 1.0000, 0.3750, 0.8600, 0.3334, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling.

### Findings

#### Internationalization

- **Right-to-left layout.** Replace the 2 physical directional properties with logical equivalents (inline-start, inline-end), which follow text direction automatically. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, color. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["DragHandle"] --> u0["BottomSheetScaffold"]
```

**Components built on DragHandle**

- [BottomSheetScaffold](spark-bottomsheetscaffold.md)

## Similarity

```mermaid
quadrantChart
    title DragHandle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DragHandle · spark: [0.93, 0.50] radius: 8, color: #1a7f37
    WaQrCode: [0.25, 0.38]
    WaSpinner: [0.25, 0.32]
    Sparkline: [0.24, 0.46]
    SandpackCodeEditor · codesandbox/sandpack-react: [0.21, 0.30]
    SandpackCodeEditor · codesandbox/sandpack-react: [0.21, 0.30]
    SandpackCodeViewer · codesandbox/sandpack-react: [0.21, 0.23]
    SandpackCodeViewer · codesandbox/sandpack-react: [0.21, 0.23]
    DragHandle · material3: [0.19, 0.30]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaQrCode](../rhodist-pilot-webawesome/awesome-me-webawesome-waqrcode.md) | @awesome.me/webawesome | Lit | 73.2 | Both can carry a label. | Only WaQrCode has text in an image. Not found in this one: what it is for. |
| [WaSpinner](../rhodist-pilot-webawesome/awesome-me-webawesome-waspinner.md) | @awesome.me/webawesome | Lit | 69.7 | Both can carry a label. | Not found in this one: what it is for. |
| [Sparkline](../vendor-chart-kit/vendor-chart-kit-sparkline.md) | @vendor/chart-kit | React | 77.9 | Both can carry a label. | Only Sparkline can show content. Not found in this one: what it is for. |
| [SandpackCodeEditor · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both can carry a label. | Only SandpackCodeEditor · @codesandbox/sandpack-react can appear only sometimes. Not found in this one: what it is for. |
| [SandpackCodeEditor · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both can carry a label. | Only SandpackCodeEditor · @codesandbox/sandpack-react can appear only sometimes. Not found in this one: what it is for. |
| [SandpackCodeViewer · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeviewer.md) | @codesandbox/sandpack-react | React | 64.5 | Both can carry a label. | Only SandpackCodeViewer · @codesandbox/sandpack-react can appear only sometimes. Not found in this one: what it is for. |
| [SandpackCodeViewer · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackcodeviewer.md) | @codesandbox/sandpack-react | React | 64.5 | Both can carry a label. | Only SandpackCodeViewer · @codesandbox/sandpack-react can appear only sometimes. Not found in this one: what it is for. |
| [DragHandle · material3](../compose-material3/material3-draghandle.md) | material3 | Jetpack Compose | 68.5 | Both can carry a label. | Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
