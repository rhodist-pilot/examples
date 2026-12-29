---
name: TooltipSingletonForceMountTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/tooltip/tooltip-singleton-force-mount-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 71.58
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - input documentation
  - state coverage
  - translatable text
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TooltipSingletonForceMountTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TooltipSingletonForceMountTest
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TooltipSingletonForceMountTest"]{1.0000, 0.4000, 0.0000, 0.7400, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: withOpenCheck. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 3 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: withOpenCheck. Add a type to each one. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Tooltip.Content"] --> c["TooltipSingletonForceMountTest"]
  p1["Tooltip.Portal"] --> c
  p2["Tooltip.Provider"] --> c
  p3["Tooltip.Root"] --> c
  p4["Tooltip.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TooltipSingletonForceMountTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TooltipSingletonForceMountTest: [0.93, 0.50] radius: 8, color: #1a7f37
    PaginationTest: [0.73, 0.39]
    RadioGroupPopoverTest: [0.73, 0.42]
    TooltipSingletonTest: [0.61, 0.48]
    TooltipTetherGapTest: [0.61, 0.47]
    AccordionHiddenUntilFoundTest: [0.48, 0.60]
    AccordionMultiHiddenUntilFoundTest: [0.48, 0.60]
    AlertDialogForceMountTest: [0.48, 0.57]
    CollapsibleForceMountTest: [0.48, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PaginationTest](tests-paginationtest.md) | tests | Svelte | 64.7 | Both are mains. Both can appear only sometimes, have text that can show content, and have text in a main and a main. | — |
| [RadioGroupPopoverTest](tests-radiogrouppopovertest.md) | tests | Svelte | 66.5 | Both are mains. Both can appear only sometimes, have text that can show content, and have text in a main and a main. | — |
| [TooltipSingletonTest](tests-tooltipsingletontest.md) | tests | Svelte | 70.2 | Both are mains. Both have text that can show content, and have text in a main and a main. | Only this one can appear only sometimes. |
| [TooltipTetherGapTest](tests-tooltiptethergaptest.md) | tests | Svelte | 69.6 | Both are mains. Both have text that can show content, and have text in a main and a main. | Only this one can appear only sometimes. |
| [AccordionHiddenUntilFoundTest](tests-accordionhiddenuntilfoundtest.md) | tests | Svelte | 77.5 | Both are mains. Both can appear only sometimes, have text that can show content, and have text in a main and a main. | Only AccordionHiddenUntilFoundTest has a button that can be pressed, and has a button in a main. |
| [AccordionMultiHiddenUntilFoundTest](tests-accordionmultihiddenuntilfoundtest.md) | tests | Svelte | 77.5 | Both are mains. Both can appear only sometimes, have text that can show content, and have text in a main and a main. | Only AccordionMultiHiddenUntilFoundTest has a button that can be pressed, and has a button in a main. |
| [AlertDialogForceMountTest](tests-alertdialogforcemounttest.md) | tests | Svelte | 76.0 | Both are mains. Both can appear only sometimes, have text that can show content, and have text in a main and a main. | Only AlertDialogForceMountTest has a button that can be pressed, and has a button in a main. |
| [CollapsibleForceMountTest](tests-collapsibleforcemounttest.md) | tests | Svelte | 76.5 | Both are mains. Both can appear only sometimes, have text that can show content, and have text in a main and a main. | Only CollapsibleForceMountTest has a button that can be pressed, and has a button in a main. |
