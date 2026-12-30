---
name: ContextMenuIntegrationTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/context-menu/context-menu-integration-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 69.63
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - state coverage
  - style overrides
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ContextMenuIntegrationTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ContextMenuIntegrationTest
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["ContextMenuIntegrationTest"]{1.0000, 0.5000, 0.0000, 0.7400, 1.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 20 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ContextMenu.Content"] --> c["ContextMenuIntegrationTest"]
  p1["ContextMenu.Item"] --> c
  p2["ContextMenu.Portal"] --> c
  p3["ContextMenu.Root"] --> c
  p4["ContextMenu.Trigger"] --> c
  p5["Dialog.Close"] --> c
  p6["Dialog.Content"] --> c
  p7["Dialog.Portal"] --> c
  p8["Dialog.Root"] --> c
  p9["Dialog.Trigger"] --> c
  p10["14 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ContextMenuIntegrationTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ContextMenuIntegrationTest: [0.93, 0.50] radius: 8, color: #1a7f37
    PaginationTest: [0.30, 0.42]
    RadioGroupPopoverTest: [0.30, 0.45]
    SliderManyStepsTest: [0.30, 0.48]
    SliderRangeTest: [0.30, 0.39]
    SliderTestMulti: [0.30, 0.43]
    SliderTestWithLabels: [0.30, 0.45]
    TextSelectionLayerTest: [0.30, 0.41]
    TooltipSingletonForceMountTest: [0.30, 0.53]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PaginationTest](tests-paginationtest.md) | tests | Svelte | 64.7 | Both are mains. Both have text in a main and a main. | Only PaginationTest can appear only sometimes, and has text that can show content. |
| [RadioGroupPopoverTest](tests-radiogrouppopovertest.md) | tests | Svelte | 66.5 | Both are mains. Both have text in a main and a main. | Only RadioGroupPopoverTest can appear only sometimes, and has text that can show content. |
| [SliderManyStepsTest](tests-slidermanystepstest.md) | tests | Svelte | 68.6 | Both are mains. Both have text in a main and a main. | Only SliderManyStepsTest can appear only sometimes. |
| [SliderRangeTest](tests-sliderrangetest.md) | tests | Svelte | 63.3 | Both are mains. Both have text in a main and a main. | Only SliderRangeTest can appear only sometimes. |
| [SliderTestMulti](tests-slidertestmulti.md) | tests | Svelte | 65.5 | Both are mains. Both have text in a main and a main. | Only SliderTestMulti can appear only sometimes. |
| [SliderTestWithLabels](tests-slidertestwithlabels.md) | tests | Svelte | 66.8 | Both are mains. Both have text in a main and a main. | Only SliderTestWithLabels can appear only sometimes and show content. |
| [TextSelectionLayerTest](tests-textselectionlayertest.md) | tests | Svelte | 64.5 | Both are mains. Both have text in a main and a main. | — |
| [TooltipSingletonForceMountTest](tests-tooltipsingletonforcemounttest.md) | tests | Svelte | 71.6 | Both are mains. Both have text in a main and a main. | Only TooltipSingletonForceMountTest can appear only sometimes, and has text that can show content. |
