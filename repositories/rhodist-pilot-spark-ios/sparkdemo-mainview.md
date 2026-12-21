---
name: MainView
repository: rhodist-pilot/spark-ios
source: Demo/Sources/Core/Scene/Main/MainView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 82.09
findings:
  - edge case coverage
  - empty state handling
  - error containment
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - style overrides
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MainView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MainView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["MainView"]{1.0000, 0.8000, 0.7500, 0.9200, 1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: otherTab. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: otherTab (slot). _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ComponentsView"] --> c["MainView"]
  p1["IconographyView"] --> c
  p2["OtherView"] --> c
```

## Similarity

```mermaid
quadrantChart
    title MainView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MainView: [0.93, 0.50] radius: 8, color: #1a7f37
    ComponentsView: [0.40, 0.27]
    IconographyView: [0.37, 0.39]
    OtherView: [0.32, 0.31]
    TypographyView: [0.31, 0.43]
    FileUploadComponentsView: [0.28, 0.38]
    ThemeView: [0.26, 0.33]
    TabNavList: [0.18, 0.27]
    TabsList: [0.18, 0.21]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComponentsView](sparkdemo-componentsview.md) | SparkDemo | SwiftUI | 68.5 | Both have a list that can go somewhere, have a link that can hold a value and go somewhere, and have an image that can show an image or media. | This one is a tab list and ComponentsView is a navigation. Only this one can appear elsewhere on the page, has a navigation that can open a popup, and has text that can set how many lines it shows. |
| [IconographyView](sparkdemo-iconographyview.md) | SparkDemo | SwiftUI | 75.6 | Both can show an image or media and appear elsewhere on the page, have a navigation that can open a popup, and have text that can set how many lines it shows. | This one is a tab list and IconographyView is a navigation. Only this one has a list that can go somewhere, and has a link that can hold a value and go somewhere. |
| [OtherView](sparkdemo-otherview.md) | SparkDemo | SwiftUI | 70.9 | Both have a list that can go somewhere, have a link that can hold a value and go somewhere, and have a link in a list. | This one is a tab list and OtherView is a navigation. Only this one has a navigation that can open a popup, has text that can set how many lines it shows, and has an image that can show an image or media. |
| [TypographyView](sparkdemo-typographyview.md) | SparkDemo | SwiftUI | 77.7 | Both have a list that can go somewhere, have a link that can hold a value and go somewhere, and have a link in a list. | This one is a tab list and TypographyView is a list. Only this one has a navigation that can open a popup, has text that can set how many lines it shows, and has an image that can show an image or media. |
| [FileUploadComponentsView](sparkdemo-fileuploadcomponentsview.md) | SparkDemo | SwiftUI | 74.8 | Both have a list that can go somewhere, have a link that can hold a value and go somewhere, and have a link in a list. | This one is a tab list and FileUploadComponentsView is a list. Only this one has a navigation that can open a popup, has text that can set how many lines it shows, and has an image that can show an image or media. |
| [ThemeView](sparkdemo-themeview.md) | SparkDemo | SwiftUI | 71.8 | Both have a list that can go somewhere, have a link that can hold a value and go somewhere, and have a link in a list. | This one is a tab list and ThemeView is a list. Only this one has a navigation that can open a popup, has text that can set how many lines it shows, and has an image that can show an image or media. |
| [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) | @rc-component/tabs | React | 68.5 | Both are tab lists. Both can appear only sometimes, and have a tab list. | Only this one has a navigation that can open a popup, has a list that can go somewhere, and has a link that can hold a value. Only TabNavList has a tab list that can respond to keys and run in a set direction, and has a button that can carry a label. |
| [TabsList](../rhodist-pilot-bits-ui/bits-ui-tabslist.md) | bits-ui | Svelte | 64.5 | Both are tab lists. Both can appear only sometimes, and have a tab list. | Only this one has a navigation that can open a popup, has a list that can go somewhere, and has a link that can hold a value. Only TabsList has a tab list that can run in a set direction and show content, and has room for content in a tab list. |
