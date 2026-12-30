---
name: DropdownMenuMultipleTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/dropdown-menu/dropdown-menu-multiple-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 79.74
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - input documentation
  - state coverage
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DropdownMenuMultipleTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownMenuMultipleTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["DropdownMenuMultipleTest"]{1.0000, 1.0000, 0.8000, 0.0000, 0.8000, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: contentProps. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 11 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DropdownMenu.Content"] --> c["DropdownMenuMultipleTest"]
  p1["DropdownMenu.Item"] --> c
  p2["DropdownMenu.Root"] --> c
  p3["DropdownMenu.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DropdownMenuMultipleTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownMenuMultipleTest: [0.93, 0.50] radius: 8, color: #1a7f37
    CollapsibleReplacementTest: [0.14, 0.34]
    AccordionMultiTestControlled: [0.13, 0.46]
    AccordionSingleTestControlled: [0.13, 0.42]
    AlertDialog.Action: [0.13, 0.51]
    AlertDialog.Cancel: [0.13, 0.51]
    AlertDialogAction: [0.13, 0.39]
    AlertDialogCancel: [0.13, 0.39]
    Button: [0.13, 0.65]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CollapsibleReplacementTest](tests-collapsiblereplacementtest.md) | tests | Svelte | 69.9 | Both can show content, and have a button. | Only CollapsibleReplacementTest has a button that can be pressed. Not found in this one: what it is for. |
| [AccordionMultiTestControlled](tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both can show content, and have a button. | Only AccordionMultiTestControlled can appear only sometimes, and has a button that can be pressed. Not found in this one: what it is for. |
| [AccordionSingleTestControlled](tests-accordionsingletestcontrolled.md) | tests | Svelte | 75.2 | Both can show content, and have a button. | Only AccordionSingleTestControlled can appear only sometimes, and has a button that can be pressed. Not found in this one: what it is for. |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both can show content, and have a button. | Only AlertDialog.Action has a button that can show content and be pressed. Not found in this one: what it is for. |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both can show content, and have a button. | Only AlertDialog.Cancel has a button that can show content and be pressed. Not found in this one: what it is for. |
| [AlertDialogAction](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both can show content, and have a button. | Only AlertDialogAction has a button that can show content and be pressed. Not found in this one: what it is for. |
| [AlertDialogCancel](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both can show content, and have a button. | Only AlertDialogCancel has a button that can show content and be pressed. Not found in this one: what it is for. |
| [Button](../mui-base-ui/base-ui-react-button.md) | @base-ui/react | React | 88.5 | Both can show content, and have a button. | Only Button has a button that can show content and be pressed. Not found in this one: what it is for. |
