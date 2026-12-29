---
name: PanelCol
repository: rhodist-pilot/naive-ui
source: src/time-picker/src/PanelCol.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 65.71
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - required input defaults
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# PanelCol

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PanelCol
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["PanelCol"]{1.0000, 0.7500, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.6667, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: clsPrefix, data, activeValue, onItemClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: data. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: data, activeValue, onItemClick. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["PanelCol"] --> u0["Panel"]
```

**Components built on PanelCol**

- [Panel](naive-ui-panel.md)

## Similarity

```mermaid
quadrantChart
    title PanelCol
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PanelCol: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionHiddenUntilFoundTest: [0.25, 0.70]
    AccordionMultiHiddenUntilFoundTest: [0.25, 0.70]
    AccordionMultiTestControlled: [0.25, 0.70]
    AccordionSingleTestControlled: [0.25, 0.66]
    AlertDialogAction: [0.25, 0.50]
    AlertDialogCancel: [0.25, 0.52]
    AlertDialogForceMountTest: [0.25, 0.67]
    AppearExample: [0.25, 0.28]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionHiddenUntilFoundTest](../rhodist-pilot-bits-ui/tests-accordionhiddenuntilfoundtest.md) | tests | Svelte | 77.5 | Both can be pressed, appear only sometimes and show content. | Only AccordionHiddenUntilFoundTest has text in a main and a button in a main. Not found in this one: what it is for. |
| [AccordionMultiHiddenUntilFoundTest](../rhodist-pilot-bits-ui/tests-accordionmultihiddenuntilfoundtest.md) | tests | Svelte | 77.5 | Both can be pressed, appear only sometimes and show content. | Only AccordionMultiHiddenUntilFoundTest has text in a main and a button in a main. Not found in this one: what it is for. |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both can be pressed, appear only sometimes and show content. | Not found in this one: what it is for. |
| [AccordionSingleTestControlled](../rhodist-pilot-bits-ui/tests-accordionsingletestcontrolled.md) | tests | Svelte | 75.2 | Both can be pressed, appear only sometimes and show content. | Not found in this one: what it is for. |
| [AlertDialogAction](../rhodist-pilot-bits-ui/bits-ui-alertdialogaction.md) | bits-ui | Svelte | 65.6 | Both can be pressed, appear only sometimes and show content. | Only AlertDialogAction has room for content in a button. Not found in this one: what it is for. |
| [AlertDialogCancel](../rhodist-pilot-bits-ui/bits-ui-alertdialogcancel.md) | bits-ui | Svelte | 66.6 | Both can be pressed, appear only sometimes and show content. | Only AlertDialogCancel has room for content in a button. Not found in this one: what it is for. |
| [AlertDialogForceMountTest](../rhodist-pilot-bits-ui/tests-alertdialogforcemounttest.md) | tests | Svelte | 76.0 | Both can be pressed, appear only sometimes and show content. | Only AlertDialogForceMountTest has text in a main and a button in a main. Not found in this one: what it is for. |
| [AppearExample](../rhodist-pilot-headlessui/playground-react-appearexample.md) | playground-react | React | 52.7 | Both can be pressed, appear only sometimes and show content. | Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
