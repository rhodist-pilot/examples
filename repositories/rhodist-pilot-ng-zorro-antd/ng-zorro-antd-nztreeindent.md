---
name: NzTreeIndent
repository: rhodist-pilot/ng-zorro-antd
source: components/tree/tree-indent.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 71.14
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - input documentation
  - pluralization
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NzTreeIndent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTreeIndent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTreeIndent"]{1.0000, 1.0000, 0.8000, 0.0000, 0.4400, 0.5952, 1.0000, 1.0000, 0.0000, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzTreeLevel, nzIsStart, nzIsEnd, nzSelectMode. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: nzTreeLevel, nzSelectMode. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `tree-indent.component.ts:40`: Do not use `new Array(singleArgument)`.
  - `tree-indent.component.ts:40`: Using a spread operator here creates a new array unnecessarily.

### Impact

```mermaid
flowchart LR
  c["NzTreeIndent"] --> u0["NzTreeNodeBuiltin"]
```

**Components built on NzTreeIndent**

- [NzTreeNodeBuiltin](ng-zorro-antd-nztreenodebuiltin.md)

## Similarity

```mermaid
quadrantChart
    title NzTreeIndent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTreeIndent: [0.93, 0.50] radius: 8, color: #1a7f37
    NavProgressBar: [0.45, 0.27]
    SegmentedGaugeSegmentUIView: [0.45, 0.70]
    SparkIcon: [0.45, 0.72]
    SparkSpinner: [0.45, 0.76]
    SparkUIProgressBar: [0.45, 0.80]
    Wave: [0.45, 0.50]
    AlertDialog.Overlay: [0.44, 0.56]
    Avatar.Placeholder: [0.44, 0.67]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavProgressBar](ng-zorro-antd-navprogressbar.md) | ng-zorro-antd | Angular | 57.4 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [SegmentedGaugeSegmentUIView](../rhodist-pilot-spark-ios/spark-segmentedgaugesegmentuiview.md) | Spark | UIKit | 82.9 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [SparkIcon](../rhodist-pilot-spark-ios/sparkcomponenticon-sparkicon.md) | SparkComponentIcon | SwiftUI | 84.6 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [SparkSpinner](../rhodist-pilot-spark-ios/sparkcomponentspinner-sparkspinner.md) | SparkComponentSpinner | SwiftUI | 86.7 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [SparkUIProgressBar](../rhodist-pilot-spark-ios/spark-sparkuiprogressbar.md) | Spark | UIKit | 88.9 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [Wave](../rhodist-pilot-naive-ui/naive-ui-wave.md) | naive-ui | Vue | 70.8 | Both can be hidden. | Not found in either: what it is for and what it is made of. |
| [AlertDialog.Overlay](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-overlay.md) | @spark-ui/components | React | 74.6 | Both can be hidden. | Only AlertDialog.Overlay can show content. Not found in either: what it is for and what it is made of. |
| [Avatar.Placeholder](../rhodist-pilot-spark-web/spark-ui-components-avatar-placeholder.md) | @spark-ui/components | React | 81.1 | Both can be hidden. | Only Avatar.Placeholder can show content. Not found in either: what it is for and what it is made of. |
