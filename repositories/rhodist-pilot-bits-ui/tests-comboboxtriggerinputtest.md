---
name: ComboboxTriggerInputTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/combobox/combobox-trigger-input-test.svelte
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
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ComboboxTriggerInputTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxTriggerInputTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ComboboxTriggerInputTest"]{1.0000, 1.0000, 0.4000, 0.0000, 0.8308, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: open. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 4 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: open. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Combobox.Content"] --> c["ComboboxTriggerInputTest"]
  p1["Combobox.Input"] --> c
  p2["Combobox.Item"] --> c
  p3["Combobox.Portal"] --> c
  p4["Combobox.Root"] --> c
  p5["Combobox.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ComboboxTriggerInputTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxTriggerInputTest: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionHiddenUntilFoundTest: [0.30, 0.53]
    AccordionMultiHiddenUntilFoundTest: [0.30, 0.53]
    AlertDialogForceMountTest: [0.30, 0.50]
    AlertDialogTest: [0.30, 0.50]
    CollapsibleForceMountTest: [0.30, 0.51]
    CollapsibleHiddenUntilFoundTest: [0.30, 0.51]
    CollapsibleTest: [0.30, 0.44]
    ComboboxForceMountTest: [0.30, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionHiddenUntilFoundTest](tests-accordionhiddenuntilfoundtest.md) | tests | Svelte | 77.5 | Both are mains. Both have text in a main, a button in a main and a main. | Only AccordionHiddenUntilFoundTest can appear only sometimes, has a button that can be pressed, and has text that can show content. |
| [AccordionMultiHiddenUntilFoundTest](tests-accordionmultihiddenuntilfoundtest.md) | tests | Svelte | 77.5 | Both are mains. Both have text in a main, a button in a main and a main. | Only AccordionMultiHiddenUntilFoundTest can appear only sometimes, has a button that can be pressed, and has text that can show content. |
| [AlertDialogForceMountTest](tests-alertdialogforcemounttest.md) | tests | Svelte | 76.0 | Both are mains. Both have text in a main, a button in a main and a main. | Only AlertDialogForceMountTest can appear only sometimes, has a button that can be pressed, and has text that can show content. |
| [AlertDialogTest](tests-alertdialogtest.md) | tests | Svelte | 76.0 | Both are mains. Both have text in a main, a button in a main and a main. | Only AlertDialogTest has a button that can be pressed, and has text that can show content. |
| [CollapsibleForceMountTest](tests-collapsibleforcemounttest.md) | tests | Svelte | 76.5 | Both are mains. Both have text in a main, a button in a main and a main. | Only CollapsibleForceMountTest can appear only sometimes, has a button that can be pressed, and has text that can show content. |
| [CollapsibleHiddenUntilFoundTest](tests-collapsiblehiddenuntilfoundtest.md) | tests | Svelte | 76.5 | Both are mains. Both have text in a main, a button in a main and a main. | Only CollapsibleHiddenUntilFoundTest has a button that can be pressed, and has text that can show content. |
| [CollapsibleTest](tests-collapsibletest.md) | tests | Svelte | 72.4 | Both are mains. Both have text in a main, a button in a main and a main. | Only CollapsibleTest has a button that can be pressed, and has text that can show content. |
| [ComboboxForceMountTest](tests-comboboxforcemounttest.md) | tests | Svelte | 70.8 | Both are mains. Both have text in a main, a button in a main and a main. | Only ComboboxForceMountTest can appear only sometimes, and has a button that can show content and be pressed. |
