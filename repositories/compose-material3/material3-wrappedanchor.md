---
name: WrappedAnchor
repository: compose/material3
source: commonMain/androidx/compose/material3/internal/BasicTooltip.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 74.9
findings:
  - component description
  - few runtime dependencies
  - input documentation
  - input naming
  - loading state handling
  - simple functions
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# WrappedAnchor

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WrappedAnchor
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["WrappedAnchor"]{1.0000, 0.8571, 0.0000, 0.4286, 0.9650, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: enableUserInput, state, forceKeyboardFocusable, hasAction, modifier, content. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 336 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["WrappedAnchor"] --> u0["BasicTooltipBox"]
```

**Components built on WrappedAnchor**

- [BasicTooltipBox](material3-basictooltipbox.md)

## Similarity

```mermaid
quadrantChart
    title WrappedAnchor
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WrappedAnchor: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogContent: [0.52, 0.42]
    AlertDialogFlowRow: [0.52, 0.29]
    ContextMenuArea: [0.52, 0.72]
    HandlePopup: [0.52, 0.46]
    NodeResizeControl: [0.52, 0.30]
    Panel: [0.52, 0.40]
    ProvideBothDefaultProviders: [0.52, 0.51]
    SearchBar: [0.52, 0.52]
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

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
