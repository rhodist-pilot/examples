---
name: ToastViewport
repository: rhodist-pilot/primitives
source: packages/react/toast/src/toast.tsx
framework: React
written or installed: written
owner: none
score: 66
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - input defaults
  - input documentation
  - labels from page
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.3.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ToastViewport

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToastViewport
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ToastViewport"]{0.8000, 1.0000, 0.9333, 0.2619, 0.4000, 0.5000, 0.6245, 1.0000, 0.0000, 0.3334, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeToast. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 12 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 27165 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 29. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 797 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `toast.tsx:314`: Expected expression to be used

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DismissableLayer.Branch"] --> c["ToastViewport"]
  p1["FocusProxy"] --> c
  p2["Primitive.ol"] --> c
  p3["VisuallyHidden"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ToastViewport
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToastViewport: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuList: [0.35, 0.50]
    PortalDemo: [0.28, 0.43]
    A11ySpinner: [0.27, 0.36]
    A11yRatingDisplay: [0.26, 0.44]
    A11yProgressTracker: [0.26, 0.40]
    A11ySkeleton: [0.26, 0.36]
    Conversations: [0.26, 0.66]
    A11yIcon: [0.26, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavigationMenuList](radix-ui-react-navigation-menu-navigationmenulist.md) | @radix-ui/react-navigation-menu | React | 66.0 | Both can appear elsewhere on the page and appear only sometimes, and have a list that can show content. | Only this one has a list that can take focus, and has text that can show content. Not found in NavigationMenuList: what it is for. |
| [PortalDemo](../rhodist-pilot-bits-ui/docs-portaldemo.md) | docs | Svelte | 61.5 | Both are regions. Both can appear elsewhere on the page and appear only sometimes. | Only this one has a list that can take focus and show content, and has text that can show content. Only PortalDemo has a region. |
| [A11ySpinner](../rhodist-pilot-spark-web/spark-a11yspinner.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes, and have text that can show content. | Only this one can appear elsewhere on the page, and has a list that can take focus and show content. Only A11ySpinner has a status in a region, text in a status and a region. |
| [A11yRatingDisplay](../rhodist-pilot-spark-web/spark-a11yratingdisplay.md) | spark | React | 62.5 | Both are regions. Both can appear only sometimes, and have text that can show content. | Only this one can appear elsewhere on the page, and has a list that can take focus and show content. Only A11yRatingDisplay has an icon in a region, room for content in a region and text in a region. |
| [A11yProgressTracker](../rhodist-pilot-spark-web/spark-a11yprogresstracker.md) | spark | React | 59.7 | Both are regions. Both can appear only sometimes, have a list that can show content, and have text that can show content. | Only this one can appear elsewhere on the page, and has a list that can take focus. Only A11yProgressTracker has a list item that can mark the current item, has a button that can carry a label, and has text that can be hidden. |
| [A11ySkeleton](../rhodist-pilot-spark-web/spark-a11yskeleton.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes, and have text that can show content. | Only this one can appear elsewhere on the page, and has a list that can take focus and show content. Only A11ySkeleton can be hidden, and has text in a region and a region. |
| [Conversations](../ant-design-x/ant-design-x-conversations.md) | @ant-design/x | React | 75.3 | Both can appear only sometimes, have a list that can show content, and have text that can show content. | This one is a region and Conversations is a list. Only this one can appear elsewhere on the page, has a list that can take focus, and has text. Only Conversations has a separator in a list and text in a separator. |
| [A11yIcon](../rhodist-pilot-spark-web/spark-a11yicon.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes, and have text that can show content. | Only this one can appear elsewhere on the page, and has a list that can take focus and show content. Only A11yIcon has an icon in a region, text in a region and a region. |
