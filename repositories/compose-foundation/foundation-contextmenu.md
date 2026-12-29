---
name: ContextMenu
repository: compose/foundation
source: commonMain/androidx/compose/foundation/contextmenu/ContextMenuArea.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 72.42
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - few runtime dependencies
  - few todos
  - import hygiene
  - input documentation
  - input naming
  - small files
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ContextMenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ContextMenu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["ContextMenu"]{1.0000, 0.8571, 0.0000, 0.5714, 0.7500, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: state, onDismiss, modifier, contextMenuBuilderBlock. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Unfinished work.** The code contains 2 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 480 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: contextMenuBuilderBlock (slot). Rename them to match. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["ContextMenuPopup"] --> c["ContextMenu"]
  c --> u0["ContextMenuArea"]
  c --> u1["ProvideBothDefaultProviders"]
```

**Components built on ContextMenu**

- [ContextMenuArea](foundation-compose-foundation-contextmenu-contextmenuarea-a766ac9f-contextmenuarea.md)
- [ProvideBothDefaultProviders](foundation-providebothdefaultproviders.md)

## Similarity

```mermaid
quadrantChart
    title ContextMenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ContextMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    BasicAlertDialog: [0.50, 0.65]
    CompositeItem: [0.50, 0.63]
    ContextMenuPopup: [0.50, 0.52]
    DetectClickFromInteractionSource: [0.50, 0.38]
    DialogHost: [0.50, 0.42]
    DockedSearchBarLayout: [0.50, 0.47]
    IconBox: [0.50, 0.44]
    Portal: [0.50, 0.53]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BasicAlertDialog](../compose-material3/material3-basicalertdialog.md) | material3 | Jetpack Compose | 81.2 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [CompositeItem](../floating-ui-floating-ui/floating-ui-react-compositeitem.md) | @floating-ui/react | React | 80.1 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [ContextMenuPopup](foundation-contextmenupopup.md) | foundation | Jetpack Compose | 73.8 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [DetectClickFromInteractionSource](../compose-material3/material3-detectclickfrominteractionsource.md) | material3 | Jetpack Compose | 65.0 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [DialogHost](../androidx-navigation/navigation-compose-dialoghost.md) | navigation-compose | Jetpack Compose | 67.7 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [DockedSearchBarLayout](../compose-material3/material3-dockedsearchbarlayout.md) | material3 | Jetpack Compose | 70.8 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [IconBox](foundation-iconbox.md) | foundation | Jetpack Compose | 69.0 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [Portal](../react-component-util/rc-component-util-portal.md) | @rc-component/util | React | 74.2 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
