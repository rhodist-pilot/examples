---
name: TooltipSingletonTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/tooltip/tooltip-singleton-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 70.24
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - input documentation
  - state coverage
  - style overrides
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

# TooltipSingletonTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TooltipSingletonTest
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TooltipSingletonTest"]{1.0000, 0.4000, 0.0000, 0.7400, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: delayDuration, skipDelayDuration. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 3 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: delayDuration, skipDelayDuration. Add a type to each one. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Tooltip.Content"] --> c["TooltipSingletonTest"]
  p1["Tooltip.Portal"] --> c
  p2["Tooltip.Provider"] --> c
  p3["Tooltip.Root"] --> c
  p4["Tooltip.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TooltipSingletonTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TooltipSingletonTest: [0.93, 0.50] radius: 8, color: #1a7f37
    TooltipTetherGapTest: [0.69, 0.49]
    PaginationTest: [0.61, 0.41]
    RadioGroupPopoverTest: [0.61, 0.44]
    TooltipSingletonForceMountTest: [0.61, 0.52]
    IconButtonNestedSlottable: [0.45, 0.17]
    AlertDialogTest: [0.44, 0.60]
    CollapsibleHiddenUntilFoundTest: [0.44, 0.60]
    CollapsibleTest: [0.44, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TooltipTetherGapTest](tests-tooltiptethergaptest.md) | tests | Svelte | 69.6 | Both are mains. Both have text that can show content, and have text in a main and a main. | — |
| [PaginationTest](tests-paginationtest.md) | tests | Svelte | 64.7 | Both are mains. Both have text that can show content, and have text in a main and a main. | Only PaginationTest can appear only sometimes. |
| [RadioGroupPopoverTest](tests-radiogrouppopovertest.md) | tests | Svelte | 66.5 | Both are mains. Both have text that can show content, and have text in a main and a main. | Only RadioGroupPopoverTest can appear only sometimes. |
| [TooltipSingletonForceMountTest](tests-tooltipsingletonforcemounttest.md) | tests | Svelte | 71.6 | Both are mains. Both have text that can show content, and have text in a main and a main. | Only TooltipSingletonForceMountTest can appear only sometimes. |
| [IconButtonNestedSlottable](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-iconbuttonnestedslottable.md) | @repo/ssr-testing | React | 50.2 | Both have text that can show content. | Not found in IconButtonNestedSlottable: what it is for. |
| [AlertDialogTest](tests-alertdialogtest.md) | tests | Svelte | 76.0 | Both are mains. Both have text that can show content, and have text in a main and a main. | Only AlertDialogTest has a button that can be pressed, and has a button in a main. |
| [CollapsibleHiddenUntilFoundTest](tests-collapsiblehiddenuntilfoundtest.md) | tests | Svelte | 76.5 | Both are mains. Both have text that can show content, and have text in a main and a main. | Only CollapsibleHiddenUntilFoundTest has a button that can be pressed, and has a button in a main. |
| [CollapsibleTest](tests-collapsibletest.md) | tests | Svelte | 72.4 | Both are mains. Both have text that can show content, and have text in a main and a main. | Only CollapsibleTest has a button that can be pressed, and has a button in a main. |
