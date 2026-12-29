---
name: Field
repository: rhodist-pilot/headlessui
source: packages/@headlessui-react/src/components/field/field.tsx
framework: React
written or installed: written
owner: none
score: 73.17
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.2.10
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Field

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Field
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Field"]{1.0000, 0.8333, 0.0714, 0.7400, 0.8572, 1.0000, 1.0000, 0.0000, 0.2500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, children, refName, disabled. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default, disabled. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 23.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DisabledProvider"] --> c["Field"]
  p1["FormFieldsProvider"] --> c
  p2["IdProvider"] --> c
  c --> u0["App"]
```

**Components built on Field**

- [App](playground-react-playgrounds-react-page-examples-combinations-form-app.md)

## Similarity

```mermaid
quadrantChart
    title Field
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Field: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogContent: [0.51, 0.45]
    AlertDialogFlowRow: [0.51, 0.32]
    AlertDialogImpl: [0.51, 0.32]
    Composite: [0.51, 0.68]
    ContextMenuArea: [0.51, 0.75]
    DatePickerDialog: [0.51, 0.47]
    DockedSearchBar: [0.51, 0.61]
    FloatingOverlay: [0.51, 0.79]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogContent](../compose-material3/material3-alertdialogcontent.md) | material3 | Jetpack Compose | 70.3 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for and what it is made of. Not found in AlertDialogContent: what it is for. |
| [AlertDialogFlowRow](../compose-material3/material3-alertdialogflowrow.md) | material3 | Jetpack Compose | 62.5 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for and what it is made of. Not found in AlertDialogFlowRow: what it is for. |
| [AlertDialogImpl](../compose-material3/material3-alertdialogimpl.md) | material3 | Jetpack Compose | 62.5 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for and what it is made of. |
| [Composite](../floating-ui-floating-ui/floating-ui-react-composite.md) | @floating-ui/react | React | 84.0 | Both can appear elsewhere on the page and show content. | Not found in either: what it is for and what it is made of. |
| [ContextMenuArea](../compose-foundation/foundation-compose-foundation-contextmenu-contextmenuarea-a766ac9f-contextmenuarea.md) | foundation | Jetpack Compose | 88.1 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for and what it is made of. Not found in ContextMenuArea: what it is for. |
| [DatePickerDialog](../compose-material3/material3-datepickerdialog.md) | material3 | Jetpack Compose | 71.5 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for and what it is made of. |
| [DockedSearchBar](../compose-material3/material3-dockedsearchbar.md) | material3 | Jetpack Compose | 79.6 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for and what it is made of. |
| [FloatingOverlay](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md) | @floating-ui/react | React | 90.4 | Both can appear elsewhere on the page and show content. | Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
