---
name: DragHandle
repository: compose/material3
source: commonMain/androidx/compose/material3/SheetDefaults.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 68.46
findings:
  - component description
  - composed content
  - error containment
  - few runtime dependencies
  - input documentation
  - loading state handling
  - locale aware formatting
  - rtl layout awareness
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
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
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DragHandle"]{1.0000, 1.0000, 0.0000, 0.5477, 0.9128, 1.0000, 0.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, width, height, shape, color. _Effort: small._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._
- **Right-to-left layout.** Replace the 2 physical directional properties with logical equivalents (inline-start, inline-end), which follow text direction automatically. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **File size.** The component is 569 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title DragHandle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DragHandle · material3: [0.93, 0.50] radius: 8, color: #1a7f37
    WaQrCode: [0.25, 0.58]
    WaSpinner: [0.25, 0.52]
    Sparkline: [0.24, 0.66]
    SandpackCodeEditor · codesandbox/sandpack-react: [0.21, 0.50]
    SandpackCodeEditor · codesandbox/sandpack-react: [0.21, 0.50]
    SandpackCodeViewer · codesandbox/sandpack-react: [0.21, 0.43]
    SandpackCodeViewer · codesandbox/sandpack-react: [0.21, 0.43]
    DragHandle · spark: [0.19, 0.70]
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
| [DragHandle · spark](../rhodist-pilot-spark-android/spark-draghandle.md) | spark | Jetpack Compose | 80.5 | Both can carry a label. | Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
