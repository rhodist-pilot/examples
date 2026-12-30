---
name: AlertDialogFlowRow
repository: compose/material3
source: commonMain/androidx/compose/material3/AlertDialog.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 62.46
findings:
  - component description
  - element access
  - error containment
  - few runtime dependencies
  - input documentation
  - input naming
  - loading state handling
  - locale aware formatting
  - small files
  - style overrides
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# AlertDialogFlowRow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AlertDialogFlowRow
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["AlertDialogFlowRow"]{1.0000, 0.6000, 0.0000, 0.4286, 0.9942, 1.0000, 0.0000, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: mainAxisSpacing, crossAxisSpacing, content. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **File size.** The component is 321 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["AlertDialogFlowRow"] --> u0["AlertDialogImpl"]
  c --> u1["DatePickerDialog"]
```

**Components built on AlertDialogFlowRow**

- [AlertDialogImpl](material3-alertdialogimpl.md)
- [DatePickerDialog](material3-datepickerdialog.md)

## Similarity

```mermaid
quadrantChart
    title AlertDialogFlowRow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AlertDialogFlowRow: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogContent: [0.52, 0.63]
    ContextMenuArea: [0.52, 0.93]
    HandlePopup: [0.52, 0.67]
    NodeResizeControl: [0.52, 0.51]
    Panel: [0.52, 0.61]
    ProvideBothDefaultProviders: [0.52, 0.72]
    SearchBar: [0.52, 0.72]
    SearchBarImpl: [0.52, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogContent](material3-alertdialogcontent.md) | material3 | Jetpack Compose | 70.3 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [ContextMenuArea](../compose-foundation/foundation-compose-foundation-contextmenu-contextmenuarea-a766ac9f-contextmenuarea.md) | foundation | Jetpack Compose | 88.1 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [HandlePopup](../compose-foundation/foundation-handlepopup.md) | foundation | Jetpack Compose | 72.6 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [NodeResizeControl](../xyflow-xyflow/xyflow-react-noderesizecontrol.md) | @xyflow/react | React | 62.9 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [Panel](../xyflow-xyflow/xyflow-react-panel.md) | @xyflow/react | React | 68.8 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [ProvideBothDefaultProviders](../compose-foundation/foundation-providebothdefaultproviders.md) | foundation | Jetpack Compose | 75.4 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [SearchBar](material3-searchbar.md) | material3 | Jetpack Compose | 76.0 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [SearchBarImpl](material3-searchbarimpl.md) | material3 | Jetpack Compose | 67.9 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
