---
name: FormFieldsProvider
repository: rhodist-pilot/headlessui
source: packages/@headlessui-react/src/internal/form-fields.tsx
framework: React
written or installed: written
owner: none
score: 63.81
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.2.10
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# FormFieldsProvider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FormFieldsProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["FormFieldsProvider"]{1.0000, 0.5000, 0.1000, 0.0000, 0.8572, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 16.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `form-fields.tsx:51`: React Hook useEffect has a missing dependency: 'd'
  - `form-fields.tsx:57`: Missing "key" prop for element in iterator.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FormFieldsContext.Provider"] --> c["FormFieldsProvider"]
  p1["Hidden"] --> c
  c --> u0["Field"]
```

**Components built on FormFieldsProvider**

- [Field](headlessui-react-field.md)

## Similarity

```mermaid
quadrantChart
    title FormFieldsProvider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FormFieldsProvider: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogContent: [0.51, 0.61]
    AlertDialogFlowRow: [0.51, 0.48]
    AlertDialogImpl: [0.51, 0.48]
    Composite: [0.51, 0.84]
    ContextMenuArea: [0.51, 0.90]
    DatePickerDialog: [0.51, 0.63]
    DockedSearchBar: [0.51, 0.76]
    Field: [0.51, 0.72]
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
| [Field](headlessui-react-field.md) | @headlessui/react | React | 76.8 | Both can appear elsewhere on the page and show content. | Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
