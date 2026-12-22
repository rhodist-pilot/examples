---
name: TimePickerDialogLayout
repository: compose/material3
source: commonMain/androidx/compose/material3/TimePickerDialog.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 78.64
findings:
  - component description
  - few runtime dependencies
  - input documentation
  - input naming
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TimePickerDialogLayout

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TimePickerDialogLayout
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["TimePickerDialogLayout"]{1.0000, 0.8333, 0.0000, 0.4286, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: confirmButton, title, modifier, modeToggleButton, dismissButton, shape, containerColor, content. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: confirmButton (slot), title (slot), modeToggleButton (slot), dismissButton (slot), content (slot). _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["TimePickerCustomLayout"] --> c["TimePickerDialogLayout"]
  c --> u0["TimePickerDialog"]
```

**Components built on TimePickerDialogLayout**

- [TimePickerDialog](material3-timepickerdialog.md)

## Similarity

```mermaid
quadrantChart
    title TimePickerDialogLayout
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TimePickerDialogLayout: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogContent: [0.52, 0.36]
    AlertDialogFlowRow: [0.52, 0.23]
    ContextMenuArea: [0.52, 0.66]
    HandlePopup: [0.52, 0.40]
    NodeResizeControl: [0.52, 0.24]
    Panel: [0.52, 0.34]
    ProvideBothDefaultProviders: [0.52, 0.45]
    SearchBar: [0.52, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogContent](material3-alertdialogcontent.md) | material3 | Jetpack Compose | 70.3 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogFlowRow](material3-alertdialogflowrow.md) | material3 | Jetpack Compose | 62.5 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [ContextMenuArea](../compose-foundation/foundation-compose-foundation-contextmenu-contextmenuarea-a766ac9f-contextmenuarea.md) | foundation | Jetpack Compose | 88.1 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [HandlePopup](../compose-foundation/foundation-handlepopup.md) | foundation | Jetpack Compose | 72.6 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [NodeResizeControl](../xyflow-xyflow/xyflow-react-noderesizecontrol.md) | @xyflow/react | React | 62.9 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [Panel](../xyflow-xyflow/xyflow-react-panel.md) | @xyflow/react | React | 68.8 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [ProvideBothDefaultProviders](../compose-foundation/foundation-providebothdefaultproviders.md) | foundation | Jetpack Compose | 75.4 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [SearchBar](material3-searchbar.md) | material3 | Jetpack Compose | 76.0 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
