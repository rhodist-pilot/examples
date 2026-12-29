---
name: CustomStepper
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/stepper/StepperExamples.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 70.42
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - locale aware formatting
  - test existence
  - text overflow handling
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CustomStepper

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CustomStepper
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["CustomStepper"]{1.0000, 1.0000, 0.9286, 0.3750, 0.0000, 0.0000, 1.0000, 1.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, value, onValueChange, title, subtitle, range, suffix, step, enabled. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title CustomStepper
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CustomStepper: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxFieldsetDisabledTest: [0.46, 0.51]
    DropdownMenuFieldsetDisabledTest: [0.46, 0.50]
    SelectFieldsetDisabledTest: [0.46, 0.51]
    A11yKbd: [0.26, 0.24]
    A11yTag: [0.26, 0.24]
    AccessibleIcon: [0.26, 0.60]
    AlertDialog.Description: [0.26, 0.55]
    AlertDialogDescription: [0.26, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxFieldsetDisabledTest](../rhodist-pilot-bits-ui/tests-comboboxfieldsetdisabledtest.md) | tests | Svelte | 70.8 | Both can be disabled, and have text that can show content. | Not found in this one: what it is for. |
| [DropdownMenuFieldsetDisabledTest](../rhodist-pilot-bits-ui/tests-dropdownmenufieldsetdisabledtest.md) | tests | Svelte | 70.2 | Both can be disabled, and have text that can show content. | Not found in this one: what it is for. |
| [SelectFieldsetDisabledTest](../rhodist-pilot-bits-ui/tests-selectfieldsetdisabledtest.md) | tests | Svelte | 70.8 | Both can be disabled, and have text that can show content. | Not found in this one: what it is for. |
| [A11yKbd](../rhodist-pilot-spark-web/spark-a11ykbd.md) | spark | React | 54.6 | Both have text that can show content. | Only this one can be disabled. Not found in this one: what it is for. |
| [A11yTag](../rhodist-pilot-spark-web/spark-a11ytag.md) | spark | React | 54.6 | Both have text that can show content. | Only this one can be disabled. Not found in this one: what it is for. |
| [AccessibleIcon](../rhodist-pilot-primitives/radix-ui-react-accessible-icon-accessibleicon.md) | @radix-ui/react-accessible-icon | React | 76.7 | Both have text that can show content. | Only this one can be disabled. Not found in either: what it is for. |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both have text that can show content. | Only this one can be disabled. Not found in this one: what it is for. |
| [AlertDialogDescription](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have text that can show content. | Only this one can be disabled. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
