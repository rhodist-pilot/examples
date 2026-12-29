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
rhodist version: source-104857db1256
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

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: otherTab. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: otherTab (slot). Rename them to match. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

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
