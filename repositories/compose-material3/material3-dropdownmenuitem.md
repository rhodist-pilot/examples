---
name: DropdownMenuItem
repository: compose/material3
source: androidMain/androidx/compose/material3/AndroidMenu.android.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 83.01
findings:
  - component description
  - few runtime dependencies
  - input documentation
  - input naming
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# DropdownMenuItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownMenuItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DropdownMenuItem"]{1.0000, 1.0000, 0.8500, 0.0000, 0.5477, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: text, onClick, modifier, leadingIcon, trailingIcon, enabled, colors, contentPadding, interactionSource. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: text (slot), leadingIcon (slot), trailingIcon (slot). _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["DropdownMenuItemContent"] --> c["DropdownMenuItem"]
```

## Similarity

```mermaid
quadrantChart
    title DropdownMenuItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownMenuItem: [0.93, 0.50] radius: 8, color: #1a7f37
    NzPopconfirm: [0.37, 0.31]
    ToastAction: [0.26, 0.17]
    ChipView: [0.25, 0.32]
    SparkCard: [0.25, 0.47]
    TextFieldSideView: [0.25, 0.36]
    NzModalConfirmContainer: [0.24, 0.46]
    AppButton: [0.24, 0.21]
    ColorSelector: [0.23, 0.12]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzPopconfirm](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpopconfirm.md) | ng-zorro-antd | Angular | 71.6 | Both can appear elsewhere on the page, be disabled, be pressed and appear only sometimes. | Not found in either: what it is for. |
| [ToastAction](../rhodist-pilot-primitives/radix-ui-react-toast-toastaction.md) | @radix-ui/react-toast | React | 63.2 | Both can appear elsewhere on the page, be pressed, appear only sometimes and show content. | Only this one can be disabled. Not found in either: what it is for. |
| [ChipView](../rhodist-pilot-spark-ios/sparkcomponentchip-chipview.md) | SparkComponentChip | SwiftUI | 72.3 | Both can appear elsewhere on the page, be pressed and appear only sometimes. | Only this one can be disabled and show content. Only ChipView has text in a button. Not found in this one: what it is for. |
| [SparkCard](../rhodist-pilot-spark-ios/sparkcomponentcard-sparkcard.md) | SparkComponentCard | SwiftUI | 81.2 | Both can appear elsewhere on the page, be pressed and appear only sometimes. | Only this one can be disabled and show content. Not found in either: what it is for. |
| [TextFieldSideView](../rhodist-pilot-spark-ios/sparkdemo-textfieldsideview.md) | SparkDemo | SwiftUI | 74.5 | Both can appear elsewhere on the page, be disabled, be pressed and appear only sometimes. | Only this one can show content. Only TextFieldSideView has an image that can show an image or media. Not found in this one: what it is for. |
| [NzModalConfirmContainer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalconfirmcontainer.md) | ng-zorro-antd | Angular | 80.5 | Both can appear elsewhere on the page, be disabled, be pressed and appear only sometimes. | Only NzModalConfirmContainer has a dialog that can take focus, and has text in a document and a button in a document. Not found in this one: what it is for. |
| [AppButton](../rhodist-pilot-acme-storefront/acme-storefront-appbutton.md) | @acme/storefront | Vue | 65.4 | Both can be disabled, be pressed, appear only sometimes and show content. | Only this one can appear elsewhere on the page. Only AppButton has text in a button. Not found in this one: what it is for. |
| [ColorSelector](../rhodist-pilot-spark-android/spark-catalog-colorselector.md) | spark-catalog | Jetpack Compose | 60.3 | Both can appear elsewhere on the page, be pressed, appear only sometimes and show content. | Only this one can be disabled. Only ColorSelector has a navigation in a dialog, a region in a dialog and a navigation in a region. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
