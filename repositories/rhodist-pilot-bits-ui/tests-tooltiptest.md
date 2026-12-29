---
name: TooltipTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/tooltip/tooltip-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 70.81
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - translatable text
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
  - SwitchTest
  - ToggleTest
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TooltipTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TooltipTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["TooltipTest"]{1.0000, 1.0000, 0.2667, 0.0000, 0.8000, 1.0000, 1.0000, 1.0000, 0.0000, 0.3333, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: open, portalProps, contentProps, providerProps, triggerProps, withCustomAnchor. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 4 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: open, portalProps, contentProps, providerProps, triggerProps, withCustomAnchor. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Tooltip.Content"] --> c["TooltipTest"]
  p1["Tooltip.Portal"] --> c
  p2["Tooltip.Provider"] --> c
  p3["Tooltip.Root"] --> c
  p4["Tooltip.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TooltipTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TooltipTest: [0.93, 0.50] radius: 8, color: #1a7f37
    LinkPreviewTest: [0.82, 0.50]
    MeterTest: [0.82, 0.57]
    ProgressTest: [0.82, 0.58]
    SwitchTest: [0.82, 0.58]
    ToggleTest: [0.82, 0.58]
    LinkPreviewForceMountTest: [0.76, 0.52]
    PopoverOverlayTest: [0.76, 0.55]
    PopoverTest: [0.76, 0.51]
```

The most similar is LinkPreviewTest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [LinkPreviewTest](tests-linkpreviewtest.md) | tests | Svelte | 70.8 | Both are mains. Both have a button that can show content and be pressed, and have a button in a main and a main. | — |
| [MeterTest](tests-metertest.md) | tests | Svelte | 75.2 | Both are mains. Both have a button that can show content and be pressed, and have a button in a main and a main. | — |
| [ProgressTest](tests-progresstest.md) | tests | Svelte | 75.6 | Both are mains. Both have a button that can show content and be pressed, and have a button in a main and a main. | — |
| [SwitchTest](tests-switchtest.md) | tests | Svelte | 75.6 | Both are mains. Both have a button that can show content and be pressed, and have a button in a main and a main. | — |
| [ToggleTest](tests-toggletest.md) | tests | Svelte | 75.6 | Both are mains. Both have a button that can show content and be pressed, and have a button in a main and a main. | — |
| [LinkPreviewForceMountTest](tests-linkpreviewforcemounttest.md) | tests | Svelte | 72.0 | Both are mains. Both have a button that can show content and be pressed, and have a button in a main and a main. | Only LinkPreviewForceMountTest can appear only sometimes. |
| [PopoverOverlayTest](tests-popoveroverlaytest.md) | tests | Svelte | 73.6 | Both are mains. Both have a button that can show content and be pressed, and have a button in a main and a main. | Only PopoverOverlayTest can appear only sometimes. |
| [PopoverTest](tests-popovertest.md) | tests | Svelte | 71.7 | Both are mains. Both have a button that can show content and be pressed, and have a button in a main and a main. | Only PopoverTest can appear only sometimes. |
