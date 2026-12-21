---
name: AlertDialogImpl
repository: compose/material3
source: commonMain/androidx/compose/material3/AlertDialog.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 62.5
findings:
  - component description
  - error containment
  - few inputs
  - few runtime dependencies
  - focus management
  - input documentation
  - input naming
  - loading state handling
  - locale aware formatting
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# AlertDialogImpl

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AlertDialogImpl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["AlertDialogImpl"]{0.3333, 1.0000, 0.7533, 0.0000, 0.4286, 0.9942, 1.0000, 0.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onDismissRequest, confirmButton, modifier, dismissButton, icon, title, text, shape, containerColor, iconContentColor, titleContentColor, textContentColor, tonalElevation, properties. _Effort: small._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: confirmButton (slot), dismissButton (slot), icon (slot), title (slot), text (slot). _Effort: large._
- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **File size.** The component is 321 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AlertDialogContent"] --> c["AlertDialogImpl"]
  p1["AlertDialogFlowRow"] --> c
```

## Similarity

```mermaid
quadrantChart
    title AlertDialogImpl
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AlertDialogImpl: [0.93, 0.50] radius: 8, color: #1a7f37
    DatePickerDialog: [0.72, 0.65]
    Composite: [0.51, 0.86]
    Field: [0.51, 0.68]
    FloatingOverlay: [0.51, 0.95]
    FormFieldsProvider: [0.51, 0.52]
    NavigationMenuSub: [0.51, 0.65]
    PortalGroup: [0.51, 0.66]
    SelectLabel: [0.51, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DatePickerDialog](material3-datepickerdialog.md) | material3 | Jetpack Compose | 71.5 | Both are alert dialogs. Both can appear elsewhere on the page and show content, and have an alert dialog and room for content in an alert dialog. | — |
| [Composite](../floating-ui-floating-ui/floating-ui-react-composite.md) | @floating-ui/react | React | 84.0 | Both can appear elsewhere on the page and show content. | Not found in Composite: what it is for and what it is made of. |
| [Field](../rhodist-pilot-headlessui/headlessui-react-field.md) | @headlessui/react | React | 73.2 | Both can appear elsewhere on the page and show content. | Not found in Field: what it is for and what it is made of. |
| [FloatingOverlay](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md) | @floating-ui/react | React | 89.3 | Both can appear elsewhere on the page and show content. | Not found in FloatingOverlay: what it is for and what it is made of. |
| [FormFieldsProvider](../rhodist-pilot-headlessui/headlessui-react-formfieldsprovider.md) | @headlessui/react | React | 63.8 | Both can appear elsewhere on the page and show content. | Not found in FormFieldsProvider: what it is for and what it is made of. |
| [NavigationMenuSub](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenusub.md) | @radix-ui/react-navigation-menu | React | 71.8 | Both can appear elsewhere on the page and show content. | Not found in NavigationMenuSub: what it is for and what it is made of. |
| [PortalGroup](../rhodist-pilot-headlessui/headlessui-react-portalgroup.md) | @headlessui/react | React | 71.9 | Both can appear elsewhere on the page and show content. | Not found in PortalGroup: what it is for and what it is made of. |
| [SelectLabel](../rhodist-pilot-primitives/radix-ui-react-select-selectlabel.md) | @radix-ui/react-select | React | 66.5 | Both can appear elsewhere on the page and show content. | Not found in SelectLabel: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
