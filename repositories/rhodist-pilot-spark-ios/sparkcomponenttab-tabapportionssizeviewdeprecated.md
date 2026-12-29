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
rhodist version: source-104857db1256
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

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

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
