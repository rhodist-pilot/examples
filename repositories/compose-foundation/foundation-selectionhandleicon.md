---
name: SelectionHandleIcon
repository: compose/foundation
source: androidMain/androidx/compose/foundation/text/selection/AndroidSelectionHandles.android.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 79.53
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input documentation
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SelectionHandleIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectionHandleIcon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["SelectionHandleIcon"]{1.0000, 1.0000, 0.0000, 0.5714, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, iconVisible, isLeft. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["SelectionHandleIcon"] --> u0["SelectionHandle"]
```

**Components built on SelectionHandleIcon**

- [SelectionHandle](foundation-selectionhandle.md)

## Similarity

```mermaid
quadrantChart
    title SelectionHandleIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectionHandleIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    BasicAlertDialog: [0.50, 0.53]
    CompositeItem: [0.50, 0.51]
    ContextMenu: [0.50, 0.38]
    ContextMenuPopup: [0.50, 0.40]
    DetectClickFromInteractionSource: [0.50, 0.26]
    DialogHost: [0.50, 0.30]
    DockedSearchBarLayout: [0.50, 0.35]
    IconBox: [0.50, 0.32]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BasicAlertDialog](../compose-material3/material3-basicalertdialog.md) | material3 | Jetpack Compose | 81.2 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [CompositeItem](../floating-ui-floating-ui/floating-ui-react-compositeitem.md) | @floating-ui/react | React | 80.1 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [ContextMenu](foundation-contextmenu.md) | foundation | Jetpack Compose | 72.4 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [ContextMenuPopup](foundation-contextmenupopup.md) | foundation | Jetpack Compose | 73.8 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [DetectClickFromInteractionSource](../compose-material3/material3-detectclickfrominteractionsource.md) | material3 | Jetpack Compose | 65.0 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [DialogHost](../androidx-navigation/navigation-compose-dialoghost.md) | navigation-compose | Jetpack Compose | 67.7 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [DockedSearchBarLayout](../compose-material3/material3-dockedsearchbarlayout.md) | material3 | Jetpack Compose | 70.8 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [IconBox](foundation-iconbox.md) | foundation | Jetpack Compose | 69.0 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
