---
name: TabItemViewDeprecated
repository: rhodist-pilot/spark-ios
source: Modules/Components/Tab/Sources/Core/View/Deprecated/SwiftUI/TabItemViewDeprecated.swift
framework: SwiftUI
written or installed: written
owner: none
score: 80.84
findings:
  - button name
  - component description
  - edge case coverage
  - interaction tests
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TabItemViewDeprecated

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabItemViewDeprecated
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["TabItemViewDeprecated"]{0.7500, 1.0000, 1.0000, 0.4000, 0.6769, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["TabItemViewDeprecated"] --> u0["TabSingleItemDeprecated"]
```

**Components built on TabItemViewDeprecated**

- [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md)

## Similarity

```mermaid
quadrantChart
    title TabItemViewDeprecated
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabItemViewDeprecated: [0.93, 0.50] radius: 8, color: #1a7f37
    TabSingleItemDeprecated: [0.69, 0.59]
    ChipView: [0.66, 0.36]
    CopyCodeButton: [0.58, 0.27]
    NzModalClose: [0.56, 0.51]
    SparkTextLink: [0.56, 0.54]
    CloseIconButton: [0.53, 0.40]
    DisplayModeToggle: [0.53, 0.58]
    NzDrawer: [0.52, 0.33]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md) | SparkComponentTab | SwiftUI | 86.1 | Both are buttons. Both can appear elsewhere on the page, carry a label and appear only sometimes, and have a button that can be pressed. | — |
| [ChipView](sparkcomponentchip-chipview.md) | SparkComponentChip | SwiftUI | 72.3 | Both are buttons. Both can appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only this one can carry a label. |
| [CopyCodeButton](../rhodist-pilot-bits-ui/docs-copycodebutton.md) | docs | Svelte | 67.1 | Both are buttons. Both can carry a label and appear only sometimes, and have a button that can be pressed. | Only this one can appear elsewhere on the page, and has text. |
| [NzModalClose](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) | ng-zorro-antd | Angular | 81.6 | Both are buttons. Both can carry a label, have a button that can be pressed, and have text. | Only this one can appear elsewhere on the page and appear only sometimes. |
| [SparkTextLink](sparkcomponenttextlink-sparktextlink.md) | SparkComponentTextLink | SwiftUI | 83.1 | Both are buttons. Both can carry a label and appear only sometimes, and have a button that can be pressed. | Only this one can appear elsewhere on the page. Only SparkTextLink can be hidden. |
| [CloseIconButton](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-dialog-modalscaffold-f93cdaf2-closeiconbutton.md) | spark | Jetpack Compose | 75.0 | Both are buttons. Both can appear elsewhere on the page and carry a label, and have a button that can be pressed. | Only this one can appear only sometimes, and has text. Only CloseIconButton has an image that can show an image or media. |
| [DisplayModeToggle](../compose-material3/material3-displaymodetoggle.md) | material3 | Jetpack Compose | 85.8 | Both are buttons. Both can appear elsewhere on the page and carry a label, and have a button that can be pressed. | Only this one can appear only sometimes, and has text. Only DisplayModeToggle has an image that can show an image or media. |
| [NzDrawer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdrawer.md) | ng-zorro-antd | Angular | 70.5 | Both can appear elsewhere on the page, carry a label and appear only sometimes, and have a button that can be pressed. | Only NzDrawer can show content. Not found in NzDrawer: what it is for. |
