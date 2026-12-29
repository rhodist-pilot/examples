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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzTreeLevel, nzIsStart, nzIsEnd, nzSelectMode. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: nzTreeLevel, nzSelectMode. Add a type to each one. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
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
