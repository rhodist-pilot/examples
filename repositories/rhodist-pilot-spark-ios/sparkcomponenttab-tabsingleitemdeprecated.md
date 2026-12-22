---
name: TabSingleItemDeprecated
repository: rhodist-pilot/spark-ios
source: Modules/Components/Tab/Sources/Core/View/Deprecated/SwiftUI/TabSingleItemDeprecated.swift
framework: SwiftUI
written or installed: written
owner: none
score: 86.06
findings:
  - component description
  - composed content
  - edge case coverage
  - input documentation
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TabSingleItemDeprecated

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabSingleItemDeprecated
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["TabSingleItemDeprecated"]{1.0000, 1.0000, 0.2857, 0.8800, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: content, index, intent, proxy, selectedIndex. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["TabItemViewDeprecated"] --> c["TabSingleItemDeprecated"]
  c --> u0["TabApportionsSizeViewDeprecated"]
  c --> u1["TabEqualSizeViewDeprecated"]
```

**Components built on TabSingleItemDeprecated**

- [TabApportionsSizeViewDeprecated](sparkcomponenttab-tabapportionssizeviewdeprecated.md)
- [TabEqualSizeViewDeprecated](sparkcomponenttab-tabequalsizeviewdeprecated.md)

## Similarity

```mermaid
quadrantChart
    title TabSingleItemDeprecated
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabSingleItemDeprecated: [0.93, 0.50] radius: 8, color: #1a7f37
    TabItemViewDeprecated: [0.69, 0.41]
    ChipView: [0.66, 0.27]
    CopyCodeButton: [0.58, 0.18]
    NzModalClose: [0.56, 0.43]
    SparkTextLink: [0.56, 0.45]
    CloseIconButton: [0.53, 0.32]
    DisplayModeToggle: [0.53, 0.50]
    NzDrawer: [0.52, 0.24]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabItemViewDeprecated](sparkcomponenttab-tabitemviewdeprecated.md) | SparkComponentTab | SwiftUI | 80.8 | Both are buttons. Both can appear elsewhere on the page, carry a label and appear only sometimes, and have a button that can be pressed. | — |
| [ChipView](sparkcomponentchip-chipview.md) | SparkComponentChip | SwiftUI | 72.3 | Both are buttons. Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only this one can carry a label. |
| [CopyCodeButton](../rhodist-pilot-bits-ui/docs-copycodebutton.md) | docs | Svelte | 67.1 | Both are buttons. Both can carry a label and appear only sometimes, and have a button that can be pressed. | Only this one can appear elsewhere on the page, and has text. |
| [NzModalClose](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) | ng-zorro-antd | Angular | 81.6 | Both are buttons. Both can carry a label, have a button that can be pressed, and have text. | Only this one can appear elsewhere on the page and appear only sometimes. |
| [SparkTextLink](sparkcomponenttextlink-sparktextlink.md) | SparkComponentTextLink | SwiftUI | 83.1 | Both are buttons. Both can carry a label and appear only sometimes, and have a button that can be pressed. | Only this one can appear elsewhere on the page. Only SparkTextLink can be hidden. |
| [CloseIconButton](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-dialog-modalscaffold-f93cdaf2-closeiconbutton.md) | spark | Jetpack Compose | 75.0 | Both are buttons. Both can appear elsewhere on the page and carry a label, and have a button that can be pressed. | Only this one can appear only sometimes, and has text. Only CloseIconButton has an image that can show an image or media. |
| [DisplayModeToggle](../compose-material3/material3-displaymodetoggle.md) | material3 | Jetpack Compose | 85.8 | Both are buttons. Both can appear elsewhere on the page and carry a label, and have a button that can be pressed. | Only this one can appear only sometimes, and has text. Only DisplayModeToggle has an image that can show an image or media. |
| [NzDrawer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdrawer.md) | ng-zorro-antd | Angular | 70.5 | Both can appear elsewhere on the page, carry a label and appear only sometimes, and have a button that can be pressed. | Only NzDrawer can show content. Not found in NzDrawer: what it is for. |
