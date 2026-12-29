---
name: AlertDialogTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/alert-dialog/alert-dialog-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 76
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
very similar components:
  - AccordionHiddenUntilFoundTest
  - AccordionMultiHiddenUntilFoundTest
  - AlertDialogForceMountTest
  - CollapsibleHiddenUntilFoundTest
  - CollapsibleTest
  - DialogTest
  - TooltipSingletonControlledTest
  - TooltipTetherTest
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# AlertDialogTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AlertDialogTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["AlertDialogTest"]{1.0000, 1.0000, 0.4000, 0.0000, 0.8308, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: open, contentProps, portalProps, titleProps, descriptionProps. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 10 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: open, contentProps, portalProps, titleProps, descriptionProps. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AlertDialog.Action"] --> c["AlertDialogTest"]
  p1["AlertDialog.Cancel"] --> c
  p2["AlertDialog.Content"] --> c
  p3["AlertDialog.Description"] --> c
  p4["AlertDialog.Overlay"] --> c
  p5["AlertDialog.Portal"] --> c
  p6["AlertDialog.Root"] --> c
  p7["AlertDialog.Title"] --> c
  p8["AlertDialog.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title AlertDialogTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AlertDialogTest: [0.93, 0.50] radius: 8, color: #1a7f37
    CollapsibleHiddenUntilFoundTest: [0.81, 0.51]
    CollapsibleTest: [0.81, 0.44]
    DialogTest: [0.81, 0.50]
    TooltipSingletonControlledTest: [0.81, 0.46]
    TooltipTetherTest: [0.81, 0.46]
    AccordionHiddenUntilFoundTest: [0.76, 0.53]
    AccordionMultiHiddenUntilFoundTest: [0.76, 0.53]
    AlertDialogForceMountTest: [0.76, 0.50]
```

The most similar is CollapsibleHiddenUntilFoundTest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CollapsibleHiddenUntilFoundTest](tests-collapsiblehiddenuntilfoundtest.md) | tests | Svelte | 76.5 | Both are mains. Both have a button that can be pressed, have text that can show content, and have text in a main and a button in a main. | — |
| [CollapsibleTest](tests-collapsibletest.md) | tests | Svelte | 72.4 | Both are mains. Both have a button that can be pressed, have text that can show content, and have text in a main and a button in a main. | — |
| [DialogTest](tests-dialogtest.md) | tests | Svelte | 76.0 | Both are mains. Both have a button that can be pressed, have text that can show content, and have text in a main and a button in a main. | — |
| [TooltipSingletonControlledTest](tests-tooltipsingletoncontrolledtest.md) | tests | Svelte | 73.3 | Both are mains. Both have a button that can be pressed, have text that can show content, and have text in a main and a button in a main. | — |
| [TooltipTetherTest](tests-tooltiptethertest.md) | tests | Svelte | 73.3 | Both are mains. Both have a button that can be pressed, have text that can show content, and have text in a main and a button in a main. | — |
| [AccordionHiddenUntilFoundTest](tests-accordionhiddenuntilfoundtest.md) | tests | Svelte | 77.5 | Both are mains. Both have a button that can be pressed, have text that can show content, and have text in a main and a button in a main. | Only AccordionHiddenUntilFoundTest can appear only sometimes. |
| [AccordionMultiHiddenUntilFoundTest](tests-accordionmultihiddenuntilfoundtest.md) | tests | Svelte | 77.5 | Both are mains. Both have a button that can be pressed, have text that can show content, and have text in a main and a button in a main. | Only AccordionMultiHiddenUntilFoundTest can appear only sometimes. |
| [AlertDialogForceMountTest](tests-alertdialogforcemounttest.md) | tests | Svelte | 76.0 | Both are mains. Both have a button that can be pressed, have text that can show content, and have text in a main and a button in a main. | Only AlertDialogForceMountTest can appear only sometimes. |
