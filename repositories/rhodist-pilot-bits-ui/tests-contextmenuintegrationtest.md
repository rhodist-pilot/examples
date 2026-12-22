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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 20 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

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
