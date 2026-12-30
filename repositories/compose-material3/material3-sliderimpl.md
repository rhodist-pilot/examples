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
rhodist version: source-253f0ffe9790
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, state, enabled, interactionSource, thumb, track. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Complexity.** One function has 65 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 2361 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unused code.** The component contains 4 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: thumb (slot), track (slot). Rename them to match. _Effort: large._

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
    InfiniteScroll: [0.15, 0.46]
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
| [InfiniteScroll](../ankeetmaini-react-infinite-scroll-component/react-infinite-scroll-component-infinitescroll.md) | react-infinite-scroll-component | React | 65.6 | Both can take focus and show content. | Only InfiniteScroll can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
