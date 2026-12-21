---
name: SliderImpl
repository: compose/material3
source: commonMain/androidx/compose/material3/Slider.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 68
findings:
  - component description
  - few runtime dependencies
  - input documentation
  - input naming
  - loading state handling
  - no dead code
  - simple functions
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SliderImpl

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SliderImpl
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["SliderImpl"]{1.0000, 0.8000, 0.0000, 0.4286, 0.4500, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, state, enabled, interactionSource, thumb, track. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 65. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 2361 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Dead code.** Remove the 4 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: thumb (slot), track (slot). _Effort: large._

### Impact

```mermaid
flowchart LR
  c["SliderImpl"] --> u0["VerticalSlider"]
```

**Components built on SliderImpl**

- [VerticalSlider](material3-verticalslider.md)

## Similarity

```mermaid
quadrantChart
    title SliderImpl
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SliderImpl: [0.93, 0.50] radius: 8, color: #1a7f37
    ScrollingList: [0.27, 0.77]
    DialogShadowFieldTest: [0.25, 0.60]
    DialogShadowRootTest: [0.25, 0.64]
    NavigationMenuTest: [0.21, 0.55]
    VerticalSlider: [0.21, 0.70]
    SelectChildTriggerTest: [0.20, 0.63]
    ContextMenuTrigger: [0.15, 0.47]
    InfiniteScroll: [0.15, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ScrollingList](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist.md) | @spark-ui/components | React | 84.4 | Both can take focus and show content. | Not found in either: what it is for. |
| [DialogShadowFieldTest](../rhodist-pilot-bits-ui/tests-dialogshadowfieldtest.md) | tests | Svelte | 74.1 | Both can take focus. | Only this one can show content. Not found in either: what it is for. |
| [DialogShadowRootTest](../rhodist-pilot-bits-ui/tests-dialogshadowroottest.md) | tests | Svelte | 76.5 | Both can take focus. | Only this one can show content. Not found in either: what it is for. |
| [NavigationMenuTest](../rhodist-pilot-bits-ui/tests-navigationmenutest.md) | tests | Svelte | 71.1 | Both can take focus. | Only this one can show content. Only NavigationMenuTest can appear only sometimes, and has a button in a main. Not found in this one: what it is for. |
| [VerticalSlider](material3-verticalslider.md) | material3 | Jetpack Compose | 80.2 | Both can take focus and show content. | Not found in either: what it is for. |
| [SelectChildTriggerTest](../rhodist-pilot-bits-ui/tests-selectchildtriggertest.md) | tests | Svelte | 76.0 | Both can take focus. | Only this one can show content. Only SelectChildTriggerTest has a button in a main. Not found in this one: what it is for. |
| [ContextMenuTrigger](../rhodist-pilot-bits-ui/bits-ui-contextmenutrigger.md) | bits-ui | Svelte | 66.1 | Both can take focus and show content. | Only ContextMenuTrigger can appear only sometimes. Not found in either: what it is for. |
| [InfiniteScroll](../ankeetmaini-react-infinite-scroll-component/react-infinite-scroll-component-infinitescroll.md) | react-infinite-scroll-component | React | 64.0 | Both can take focus and show content. | Only InfiniteScroll can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
