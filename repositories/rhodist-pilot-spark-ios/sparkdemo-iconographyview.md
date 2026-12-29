---
name: IconographyView
repository: rhodist-pilot/spark-ios
source: Demo/Sources/Core/Scene/Iconography/View/IconographyView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 75.58
findings:
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few hardcoded values
  - pluralization
  - style overrides
  - theme compatibility
  - translatable text
  - typography tokens
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# IconographyView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title IconographyView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["IconographyView"]{0.7613, 1.0000, 0.4000, 0.9200, 1.0000, 1.0000, 1.0000, 0.2857, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Design Token Compliance

- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["IconographyView"] --> u0["MainView"]
```

**Components built on IconographyView**

- [MainView](sparkdemo-mainview.md)

## Similarity

```mermaid
quadrantChart
    title IconographyView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    IconographyView: [0.93, 0.50] radius: 8, color: #1a7f37
    MainView: [0.37, 0.61]
    CodeSyntaxView: [0.30, 0.46]
    BottomBarPortrait: [0.27, 0.51]
    ComponentDisplayView: [0.26, 0.49]
    ComponentViewable: [0.26, 0.62]
    ElevationView: [0.24, 0.62]
    DropShadowView: [0.24, 0.55]
    ComponentsView: [0.24, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MainView](sparkdemo-mainview.md) | SparkDemo | SwiftUI | 82.1 | Both can show an image or media and appear elsewhere on the page, have a navigation that can open a popup, and have text that can set how many lines it shows. | This one is a navigation and MainView is a tab list. Only MainView has a list that can go somewhere, and has a link that can hold a value and go somewhere. |
| [CodeSyntaxView](sparkdemo-codesyntaxview.md) | SparkDemo | SwiftUI | 73.3 | Both are navigations. Both have a scrolling area in a navigation, a list in a scrolling area, text in a list and a navigation. | Only this one can show an image or media, has a navigation that can open a popup, and has text that can set how many lines it shows. Only CodeSyntaxView has a button that can be pressed, and has text in a scrolling area. |
| [BottomBarPortrait](../rhodist-pilot-spark-android/spark-bottombarportrait.md) | spark | Jetpack Compose | 76.5 | Both are navigations. Both can appear elsewhere on the page and appear only sometimes, and have a navigation. | Only this one can show an image or media, has a navigation that can open a popup, and has text that can set how many lines it shows. |
| [ComponentDisplayView](sparkdemo-componentdisplayview.md) | SparkDemo | SwiftUI | 75.1 | Both can open a popup, appear elsewhere on the page and appear only sometimes, and have a list. | Only this one can show an image or media, has text that can set how many lines it shows, and has a scrolling area in a navigation. Not found in ComponentDisplayView: what it is for. |
| [ComponentViewable](sparkdemo-componentviewable.md) | SparkDemo | SwiftUI | 82.6 | Both can open a popup, appear elsewhere on the page and appear only sometimes, and have a list. | Only this one can show an image or media, has text that can set how many lines it shows, and has a scrolling area in a navigation. Not found in ComponentViewable: what it is for. |
| [ElevationView](sparkdemo-elevationview.md) | SparkDemo | SwiftUI | 82.7 | Both can appear only sometimes, have text that can set how many lines it shows, and have text in a list and a list. | This one is a navigation and ElevationView is a list. Only this one can show an image or media and appear elsewhere on the page, and has a navigation that can open a popup. Only ElevationView has a list in a region. |
| [DropShadowView](sparkdemo-dropshadowview.md) | SparkDemo | SwiftUI | 78.8 | Both can appear only sometimes, have text that can set how many lines it shows, and have text in a list and a list. | This one is a navigation and DropShadowView is a region. Only this one can show an image or media and appear elsewhere on the page, and has a navigation that can open a popup. Only DropShadowView has a list in a region. |
| [ComponentsView](sparkdemo-componentsview.md) | SparkDemo | SwiftUI | 68.5 | Both are navigations. Both can show an image or media and appear only sometimes, and have a navigation and a list. | Only this one can appear elsewhere on the page, has a navigation that can open a popup, and has text that can set how many lines it shows. Only ComponentsView has a list that can go somewhere, and has a link that can hold a value and go somewhere. |
