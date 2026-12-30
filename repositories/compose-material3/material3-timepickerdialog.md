---
name: TimePickerDialog
repository: compose/material3
source: commonMain/androidx/compose/material3/TimePickerDialog.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 77.86
findings:
  - component description
  - few runtime dependencies
  - focus management
  - input naming
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TimePickerDialog

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TimePickerDialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TimePickerDialog"]{0.3333, 1.0000, 0.8611, 0.5714, 0.5477, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: confirmButton (slot), title (slot), modeToggleButton (slot), dismissButton (slot), content (slot). Rename them to match. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["TimePickerDialogLayout"] --> c["TimePickerDialog"]
```

## Similarity

```mermaid
quadrantChart
    title TimePickerDialog
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TimePickerDialog: [0.93, 0.50] radius: 8, color: #1a7f37
    Composite: [0.51, 0.60]
    Field: [0.51, 0.48]
    FloatingOverlay: [0.51, 0.71]
    FormFieldsProvider: [0.51, 0.27]
    NavigationMenuSub: [0.51, 0.42]
    PortalGroup: [0.51, 0.40]
    SelectLabel: [0.51, 0.33]
    ToastDescription: [0.51, 0.24]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Composite](../floating-ui-floating-ui/floating-ui-react-composite.md) | @floating-ui/react | React | 84.0 | Both can appear elsewhere on the page and show content. | Not found in Composite: what it is for and what it is made of. |
| [Field](../rhodist-pilot-headlessui/headlessui-react-field.md) | @headlessui/react | React | 76.8 | Both can appear elsewhere on the page and show content. | Not found in Field: what it is for and what it is made of. |
| [FloatingOverlay](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md) | @floating-ui/react | React | 90.4 | Both can appear elsewhere on the page and show content. | Not found in FloatingOverlay: what it is for and what it is made of. |
| [FormFieldsProvider](../rhodist-pilot-headlessui/headlessui-react-formfieldsprovider.md) | @headlessui/react | React | 63.8 | Both can appear elsewhere on the page and show content. | Not found in FormFieldsProvider: what it is for and what it is made of. |
| [NavigationMenuSub](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenusub.md) | @radix-ui/react-navigation-menu | React | 73.3 | Both can appear elsewhere on the page and show content. | Not found in NavigationMenuSub: what it is for and what it is made of. |
| [PortalGroup](../rhodist-pilot-headlessui/headlessui-react-portalgroup.md) | @headlessui/react | React | 71.9 | Both can appear elsewhere on the page and show content. | Not found in PortalGroup: what it is for and what it is made of. |
| [SelectLabel](../rhodist-pilot-primitives/radix-ui-react-select-selectlabel.md) | @radix-ui/react-select | React | 67.5 | Both can appear elsewhere on the page and show content. | Not found in SelectLabel: what it is for and what it is made of. |
| [ToastDescription](../rhodist-pilot-primitives/radix-ui-react-toast-toastdescription.md) | @radix-ui/react-toast | React | 62.4 | Both can appear elsewhere on the page and show content. | Not found in ToastDescription: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
