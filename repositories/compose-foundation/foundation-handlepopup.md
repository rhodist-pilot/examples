---
name: HandlePopup
repository: compose/foundation
source: androidMain/androidx/compose/foundation/text/selection/AndroidSelectionHandles.android.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 72.59
findings:
  - component description
  - element access
  - few runtime dependencies
  - input documentation
  - input naming
  - style overrides
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# HandlePopup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title HandlePopup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["HandlePopup"]{1.0000, 0.6000, 0.0000, 0.5714, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: positionProvider, handleReferencePoint, content. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Popup"] --> c["HandlePopup"]
  c --> u0["CursorHandle"]
  c --> u1["SelectionHandle"]
```

**Components built on HandlePopup**

- [CursorHandle](foundation-cursorhandle.md)
- [SelectionHandle](foundation-selectionhandle.md)

## Similarity

```mermaid
quadrantChart
    title HandlePopup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    HandlePopup: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogContent: [0.52, 0.46]
    AlertDialogFlowRow: [0.52, 0.33]
    ContextMenuArea: [0.52, 0.76]
    NodeResizeControl: [0.52, 0.34]
    Panel: [0.52, 0.44]
    ProvideBothDefaultProviders: [0.52, 0.55]
    SearchBar: [0.52, 0.56]
    SearchBarImpl: [0.52, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogContent](../compose-material3/material3-alertdialogcontent.md) | material3 | Jetpack Compose | 70.3 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogFlowRow](../compose-material3/material3-alertdialogflowrow.md) | material3 | Jetpack Compose | 62.5 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [ContextMenuArea](foundation-compose-foundation-contextmenu-contextmenuarea-a766ac9f-contextmenuarea.md) | foundation | Jetpack Compose | 88.1 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [NodeResizeControl](../xyflow-xyflow/xyflow-react-noderesizecontrol.md) | @xyflow/react | React | 62.9 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [Panel](../xyflow-xyflow/xyflow-react-panel.md) | @xyflow/react | React | 68.8 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [ProvideBothDefaultProviders](foundation-providebothdefaultproviders.md) | foundation | Jetpack Compose | 75.4 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [SearchBar](../compose-material3/material3-searchbar.md) | material3 | Jetpack Compose | 76.0 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [SearchBarImpl](../compose-material3/material3-searchbarimpl.md) | material3 | Jetpack Compose | 67.9 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
