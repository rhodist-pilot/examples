---
name: DialogHost
repository: androidx/navigation
source: commonMain/androidx/navigation/compose/DialogHost.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 67.66
findings:
  - component description
  - composed content
  - element access
  - error containment
  - few runtime dependencies
  - input documentation
  - loading state handling
  - style overrides
  - tree shakability
very similar components: none
component version: 2.10.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DialogHost

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DialogHost
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["DialogHost"]{1.0000, 0.7500, 0.0000, 0.4762, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: dialogNavigator. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 8 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["LaunchedEffect"] --> c["DialogHost"]
  p1["PopulateVisibleList"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DialogHost
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DialogHost: [0.93, 0.50] radius: 8, color: #1a7f37
    BasicAlertDialog: [0.50, 0.73]
    CompositeItem: [0.50, 0.71]
    ContextMenu: [0.50, 0.58]
    ContextMenuPopup: [0.50, 0.60]
    DetectClickFromInteractionSource: [0.50, 0.46]
    DockedSearchBarLayout: [0.50, 0.55]
    IconBox: [0.50, 0.52]
    Portal: [0.50, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BasicAlertDialog](../compose-material3/material3-basicalertdialog.md) | material3 | Jetpack Compose | 81.2 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [CompositeItem](../floating-ui-floating-ui/floating-ui-react-compositeitem.md) | @floating-ui/react | React | 80.1 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [ContextMenu](../compose-foundation/foundation-contextmenu.md) | foundation | Jetpack Compose | 72.4 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [ContextMenuPopup](../compose-foundation/foundation-contextmenupopup.md) | foundation | Jetpack Compose | 73.8 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [DetectClickFromInteractionSource](../compose-material3/material3-detectclickfrominteractionsource.md) | material3 | Jetpack Compose | 65.0 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [DockedSearchBarLayout](../compose-material3/material3-dockedsearchbarlayout.md) | material3 | Jetpack Compose | 70.8 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [IconBox](../compose-foundation/foundation-iconbox.md) | foundation | Jetpack Compose | 69.0 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |
| [Portal](../react-component-util/rc-component-util-portal.md) | @rc-component/util | React | 74.2 | Both can appear elsewhere on the page. | Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
