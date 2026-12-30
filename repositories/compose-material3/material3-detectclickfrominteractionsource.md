---
name: DetectClickFromInteractionSource
repository: compose/material3
source: commonMain/androidx/compose/material3/SearchBar.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 65.03
findings:
  - component description
  - composed content
  - element access
  - few runtime dependencies
  - few todos
  - input documentation
  - loading state handling
  - simple functions
  - small files
  - style overrides
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DetectClickFromInteractionSource

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DetectClickFromInteractionSource
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["DetectClickFromInteractionSource"]{1.0000, 0.8000, 0.0000, 0.4286, 0.6750, 1.0000, 0.5000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: interactionSource, onClick. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **File size.** The component is 2088 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 20 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 2 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["LaunchedEffect"] --> c["DetectClickFromInteractionSource"]
  c --> u0["InputField"]
```

**Components built on DetectClickFromInteractionSource**

- [InputField](material3-inputfield.md)

## Similarity

```mermaid
quadrantChart
    title DetectClickFromInteractionSource
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DetectClickFromInteractionSource: [0.93, 0.50] radius: 8, color: #1a7f37
    BasicAlertDialog: [0.50, 0.77]
    CompositeItem: [0.50, 0.75]
    ContextMenu: [0.50, 0.62]
    ContextMenuPopup: [0.50, 0.65]
    DialogHost: [0.50, 0.54]
    DockedSearchBarLayout: [0.50, 0.60]
    IconBox: [0.50, 0.57]
    Portal: [0.50, 0.65]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BasicAlertDialog](material3-basicalertdialog.md) | material3 | Jetpack Compose | 81.2 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [CompositeItem](../floating-ui-floating-ui/floating-ui-react-compositeitem.md) | @floating-ui/react | React | 80.1 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [ContextMenu](../compose-foundation/foundation-contextmenu.md) | foundation | Jetpack Compose | 72.4 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [ContextMenuPopup](../compose-foundation/foundation-contextmenupopup.md) | foundation | Jetpack Compose | 73.8 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [DialogHost](../androidx-navigation/navigation-compose-dialoghost.md) | navigation-compose | Jetpack Compose | 67.7 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [DockedSearchBarLayout](material3-dockedsearchbarlayout.md) | material3 | Jetpack Compose | 70.8 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [IconBox](../compose-foundation/foundation-iconbox.md) | foundation | Jetpack Compose | 69.0 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [Portal](../react-component-util/rc-component-util-portal.md) | @rc-component/util | React | 74.2 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
