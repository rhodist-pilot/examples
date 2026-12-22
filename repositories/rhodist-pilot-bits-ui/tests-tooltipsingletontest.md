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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: delayDuration, skipDelayDuration. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 3 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: delayDuration, skipDelayDuration. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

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
