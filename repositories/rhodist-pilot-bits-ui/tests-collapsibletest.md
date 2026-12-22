---
name: CollapsibleTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/collapsible/collapsible-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 72.38
findings:
  - accessibility tests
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
very similar components:
  - AccordionHiddenUntilFoundTest
  - AccordionMultiHiddenUntilFoundTest
  - AlertDialogForceMountTest
  - AlertDialogTest
  - CollapsibleHiddenUntilFoundTest
  - DialogTest
  - TooltipSingletonControlledTest
  - TooltipTetherTest
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# CollapsibleTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CollapsibleTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["CollapsibleTest"]{1.0000, 1.0000, 0.4000, 0.0000, 0.5385, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: open. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 3 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: open. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Collapsible.Content"] --> c["CollapsibleTest"]
  p1["Collapsible.Root"] --> c
  p2["Collapsible.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title CollapsibleTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CollapsibleTest: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogTest: [0.81, 0.56]
    CollapsibleHiddenUntilFoundTest: [0.81, 0.57]
    DialogTest: [0.81, 0.56]
    TooltipSingletonControlledTest: [0.81, 0.52]
    TooltipTetherTest: [0.81, 0.52]
    AccordionHiddenUntilFoundTest: [0.76, 0.59]
    AccordionMultiHiddenUntilFoundTest: [0.76, 0.59]
    AlertDialogForceMountTest: [0.76, 0.56]
```

The most similar is AlertDialogTest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogTest](tests-alertdialogtest.md) | tests | Svelte | 76.0 | Both are mains. Both have a button that can be pressed, have text that can show content, and have text in a main and a button in a main. | — |
| [CollapsibleHiddenUntilFoundTest](tests-collapsiblehiddenuntilfoundtest.md) | tests | Svelte | 76.5 | Both are mains. Both have a button that can be pressed, have text that can show content, and have text in a main and a button in a main. | — |
| [DialogTest](tests-dialogtest.md) | tests | Svelte | 76.0 | Both are mains. Both have a button that can be pressed, have text that can show content, and have text in a main and a button in a main. | — |
| [TooltipSingletonControlledTest](tests-tooltipsingletoncontrolledtest.md) | tests | Svelte | 73.3 | Both are mains. Both have a button that can be pressed, have text that can show content, and have text in a main and a button in a main. | — |
| [TooltipTetherTest](tests-tooltiptethertest.md) | tests | Svelte | 73.3 | Both are mains. Both have a button that can be pressed, have text that can show content, and have text in a main and a button in a main. | — |
| [AccordionHiddenUntilFoundTest](tests-accordionhiddenuntilfoundtest.md) | tests | Svelte | 77.5 | Both are mains. Both have a button that can be pressed, have text that can show content, and have text in a main and a button in a main. | Only AccordionHiddenUntilFoundTest can appear only sometimes. |
| [AccordionMultiHiddenUntilFoundTest](tests-accordionmultihiddenuntilfoundtest.md) | tests | Svelte | 77.5 | Both are mains. Both have a button that can be pressed, have text that can show content, and have text in a main and a button in a main. | Only AccordionMultiHiddenUntilFoundTest can appear only sometimes. |
| [AlertDialogForceMountTest](tests-alertdialogforcemounttest.md) | tests | Svelte | 76.0 | Both are mains. Both have a button that can be pressed, have text that can show content, and have text in a main and a button in a main. | Only AlertDialogForceMountTest can appear only sometimes. |
