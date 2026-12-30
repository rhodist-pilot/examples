---
name: SwitchTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/switch/switch-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 78.87
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - input documentation
  - state coverage
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - LinkPreviewForceMountTest
  - LinkPreviewTest
  - MeterTest
  - PopoverOverlayTest
  - PopoverTest
  - ProgressTest
  - ToggleTest
  - TooltipTest
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SwitchTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SwitchTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SwitchTest"]{1.0000, 1.0000, 0.4000, 0.0000, 0.8000, 1.0000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: checked. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: checked. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Switch.Root"] --> c["SwitchTest"]
  p1["Switch.Thumb"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SwitchTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SwitchTest: [0.93, 0.50] radius: 8, color: #1a7f37
    LinkPreviewTest: [0.82, 0.37]
    MeterTest: [0.82, 0.49]
    ProgressTest: [0.82, 0.50]
    ToggleTest: [0.82, 0.45]
    TooltipTest: [0.82, 0.37]
    LinkPreviewForceMountTest: [0.76, 0.39]
    PopoverOverlayTest: [0.76, 0.41]
    PopoverTest: [0.76, 0.38]
```

The most similar is LinkPreviewTest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [LinkPreviewTest](tests-linkpreviewtest.md) | tests | Svelte | 70.8 | Both are mains. Both have a button that can show content and be pressed, and have a button in a main and a main. | — |
| [MeterTest](tests-metertest.md) | tests | Svelte | 78.5 | Both are mains. Both have a button that can show content and be pressed, and have a button in a main and a main. | — |
| [ProgressTest](tests-progresstest.md) | tests | Svelte | 78.9 | Both are mains. Both have a button that can show content and be pressed, and have a button in a main and a main. | — |
| [ToggleTest](tests-toggletest.md) | tests | Svelte | 75.6 | Both are mains. Both have a button that can show content and be pressed, and have a button in a main and a main. | — |
| [TooltipTest](tests-tooltiptest.md) | tests | Svelte | 70.8 | Both are mains. Both have a button that can show content and be pressed, and have a button in a main and a main. | — |
| [LinkPreviewForceMountTest](tests-linkpreviewforcemounttest.md) | tests | Svelte | 72.0 | Both are mains. Both have a button that can show content and be pressed, and have a button in a main and a main. | Only LinkPreviewForceMountTest can appear only sometimes. |
| [PopoverOverlayTest](tests-popoveroverlaytest.md) | tests | Svelte | 73.6 | Both are mains. Both have a button that can show content and be pressed, and have a button in a main and a main. | Only PopoverOverlayTest can appear only sometimes. |
| [PopoverTest](tests-popovertest.md) | tests | Svelte | 71.7 | Both are mains. Both have a button that can show content and be pressed, and have a button in a main and a main. | Only PopoverTest can appear only sometimes. |

## What could not be checked

- **Translatable text.** Not checked, because Rhodist could not tell where this component's text comes from. This does not affect the score.
