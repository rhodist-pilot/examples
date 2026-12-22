---
name: VerticalSlider
repository: compose/material3
source: commonMain/androidx/compose/material3/Slider.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 80.16
findings:
  - component description
  - few runtime dependencies
  - input naming
  - loading state handling
  - no dead code
  - simple functions
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# VerticalSlider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title VerticalSlider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["VerticalSlider"]{1.0000, 1.0000, 0.8571, 0.5714, 0.4286, 0.4500, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 65. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 2361 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Dead code.** Remove the 4 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: thumb (slot), track (slot). _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["SliderImpl"] --> c["VerticalSlider"]
```

## Similarity

```mermaid
quadrantChart
    title VerticalSlider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    VerticalSlider: [0.93, 0.50] radius: 8, color: #1a7f37
    ScrollingList: [0.27, 0.57]
    DialogShadowFieldTest: [0.25, 0.40]
    DialogShadowRootTest: [0.25, 0.44]
    NavigationMenuTest: [0.21, 0.35]
    SliderImpl: [0.21, 0.30]
    SelectChildTriggerTest: [0.20, 0.43]
    ContextMenuTrigger: [0.15, 0.27]
    InfiniteScroll: [0.15, 0.23]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ScrollingList](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist.md) | @spark-ui/components | React | 84.4 | Both can take focus and show content. | Not found in either: what it is for. |
| [DialogShadowFieldTest](../rhodist-pilot-bits-ui/tests-dialogshadowfieldtest.md) | tests | Svelte | 74.1 | Both can take focus. | Only this one can show content. Not found in either: what it is for. |
| [DialogShadowRootTest](../rhodist-pilot-bits-ui/tests-dialogshadowroottest.md) | tests | Svelte | 76.5 | Both can take focus. | Only this one can show content. Not found in either: what it is for. |
| [NavigationMenuTest](../rhodist-pilot-bits-ui/tests-navigationmenutest.md) | tests | Svelte | 71.1 | Both can take focus. | Only this one can show content. Only NavigationMenuTest can appear only sometimes, and has a button in a main. Not found in this one: what it is for. |
| [SliderImpl](material3-sliderimpl.md) | material3 | Jetpack Compose | 68.0 | Both can take focus and show content. | Not found in either: what it is for. |
| [SelectChildTriggerTest](../rhodist-pilot-bits-ui/tests-selectchildtriggertest.md) | tests | Svelte | 76.0 | Both can take focus. | Only this one can show content. Only SelectChildTriggerTest has a button in a main. Not found in this one: what it is for. |
| [ContextMenuTrigger](../rhodist-pilot-bits-ui/bits-ui-contextmenutrigger.md) | bits-ui | Svelte | 66.1 | Both can take focus and show content. | Only ContextMenuTrigger can appear only sometimes. Not found in either: what it is for. |
| [InfiniteScroll](../ankeetmaini-react-infinite-scroll-component/react-infinite-scroll-component-infinitescroll.md) | react-infinite-scroll-component | React | 64.0 | Both can take focus and show content. | Only InfiniteScroll can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
