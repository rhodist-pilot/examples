---
name: Title
repository: compose/material3
source: commonMain/androidx/compose/material3/TimePickerDialog.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 74.28
findings:
  - component description
  - composed content
  - few hardcoded values
  - few runtime dependencies
  - rtl layout awareness
  - spacing tokens
  - text overflow handling
  - theme compatibility
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Title

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Title
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Composition & Integration"], a8["Security"]
  curve c["Title"]{0.6291, 1.0000, 0.5714, 0.5477, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Right-to-left layout.** The layout has 1 style fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title Title
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Title: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectValue: [0.57, 0.44]
    BasicAlertDialog: [0.50, 0.61]
    CompositeItem: [0.50, 0.60]
    ContextMenu: [0.50, 0.47]
    ContextMenuPopup: [0.50, 0.49]
    DetectClickFromInteractionSource: [0.50, 0.35]
    DialogHost: [0.50, 0.39]
    DockedSearchBarLayout: [0.50, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectValue](../rhodist-pilot-primitives/radix-ui-react-select-selectvalue.md) | @radix-ui/react-select | React | 70.8 | Both are text. Both can appear elsewhere on the page, and have text. | Only SelectValue can appear only sometimes and show content, and has room for content in text. |
| [BasicAlertDialog](material3-basicalertdialog.md) | material3 | Jetpack Compose | 81.2 | Both can appear elsewhere on the page. | Not found in BasicAlertDialog: what it is for and what it is made of. |
| [CompositeItem](../floating-ui-floating-ui/floating-ui-react-compositeitem.md) | @floating-ui/react | React | 80.1 | Both can appear elsewhere on the page. | Not found in CompositeItem: what it is for and what it is made of. |
| [ContextMenu](../compose-foundation/foundation-contextmenu.md) | foundation | Jetpack Compose | 72.4 | Both can appear elsewhere on the page. | Not found in ContextMenu: what it is for and what it is made of. |
| [ContextMenuPopup](../compose-foundation/foundation-contextmenupopup.md) | foundation | Jetpack Compose | 73.8 | Both can appear elsewhere on the page. | Not found in ContextMenuPopup: what it is for and what it is made of. |
| [DetectClickFromInteractionSource](material3-detectclickfrominteractionsource.md) | material3 | Jetpack Compose | 65.0 | Both can appear elsewhere on the page. | Not found in DetectClickFromInteractionSource: what it is for and what it is made of. |
| [DialogHost](../androidx-navigation/navigation-compose-dialoghost.md) | navigation-compose | Jetpack Compose | 67.7 | Both can appear elsewhere on the page. | Not found in DialogHost: what it is for and what it is made of. |
| [DockedSearchBarLayout](material3-dockedsearchbarlayout.md) | material3 | Jetpack Compose | 70.8 | Both can appear elsewhere on the page. | Not found in DockedSearchBarLayout: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
