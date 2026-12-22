---
name: TabApportionsSizeViewDeprecated
repository: rhodist-pilot/spark-ios
source: Modules/Components/Tab/Sources/Core/View/Deprecated/SwiftUI/TabApportionsSizeViewDeprecated.swift
framework: SwiftUI
written or installed: written
owner: none
score: 64.37
findings:
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few hardcoded values
  - pluralization
  - spacing tokens
  - style overrides
  - theme compatibility
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TabApportionsSizeViewDeprecated

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabApportionsSizeViewDeprecated
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TabApportionsSizeViewDeprecated"]{0.2743, 1.0000, 0.4000, 0.8800, 1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["TabBackgroundLineDeprecated"] --> c["TabApportionsSizeViewDeprecated"]
  p1["TabSingleItemDeprecated"] --> c
  c --> u0["TabView"]
```

**Components built on TabApportionsSizeViewDeprecated**

- [TabView](sparkcomponenttab-tabview.md)

## Similarity

```mermaid
quadrantChart
    title TabApportionsSizeViewDeprecated
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabApportionsSizeViewDeprecated: [0.93, 0.50] radius: 8, color: #1a7f37
    TabEqualSizeViewDeprecated: [0.58, 0.50]
    TabView: [0.57, 0.73]
    TabItemViewDeprecated: [0.46, 0.77]
    TabSingleItemDeprecated: [0.46, 0.86]
    NzDrawer: [0.45, 0.60]
    ChipView: [0.41, 0.63]
    SparkCard: [0.40, 0.78]
    CopyCodeButton: [0.35, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabEqualSizeViewDeprecated](sparkcomponenttab-tabequalsizeviewdeprecated.md) | SparkComponentTab | SwiftUI | 64.4 | Both can appear elsewhere on the page and carry a label, and have a button that can be pressed. | Not found in either: what it is for. |
| [TabView](sparkcomponenttab-tabview.md) | SparkComponentTab | SwiftUI | 78.4 | Both can appear elsewhere on the page and carry a label, and have a button that can be pressed. | Not found in either: what it is for. |
| [TabItemViewDeprecated](sparkcomponenttab-tabitemviewdeprecated.md) | SparkComponentTab | SwiftUI | 80.8 | Both can appear elsewhere on the page, carry a label and appear only sometimes, and have a button that can be pressed. | Only this one has a scrolling area and a button in a list. Only TabItemViewDeprecated has a button. Not found in this one: what it is for. |
| [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md) | SparkComponentTab | SwiftUI | 86.1 | Both can appear elsewhere on the page, carry a label and appear only sometimes, and have a button that can be pressed. | Only this one has a scrolling area and a button in a list. Only TabSingleItemDeprecated has a button. Not found in this one: what it is for. |
| [NzDrawer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdrawer.md) | ng-zorro-antd | Angular | 70.5 | Both can appear elsewhere on the page, carry a label and appear only sometimes, and have a button that can be pressed. | Only this one has a button in a list and a list in a scrolling area. Only NzDrawer can show content, and has a button. Not found in either: what it is for. |
| [ChipView](sparkcomponentchip-chipview.md) | SparkComponentChip | SwiftUI | 72.3 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only this one can carry a label, and has a scrolling area. Only ChipView has a button. Not found in this one: what it is for. |
| [SparkCard](sparkcomponentcard-sparkcard.md) | SparkComponentCard | SwiftUI | 81.2 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only this one can carry a label, and has a scrolling area. Only SparkCard has a button. Not found in either: what it is for. |
| [CopyCodeButton](../rhodist-pilot-bits-ui/docs-copycodebutton.md) | docs | Svelte | 67.1 | Both can carry a label and appear only sometimes, and have a button that can be pressed. | Only this one can appear elsewhere on the page, and has a scrolling area. Only CopyCodeButton has a button. Not found in this one: what it is for. |
