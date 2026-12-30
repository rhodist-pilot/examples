---
name: MenuFilterPopup
repository: mui/base-ui
source: menu/filter-root/MenuFilterPopup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 81.36
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# MenuFilterPopup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuFilterPopup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MenuFilterPopup"]{1.0000, 1.0000, 0.8333, 0.3810, 0.8572, 0.8792, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 98.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 12.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["MenuPopupPlain"] --> c["MenuFilterPopup"]
```

## Similarity

```mermaid
quadrantChart
    title MenuFilterPopup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuFilterPopup: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverPopup: [0.32, 0.49]
    Dialog.Content: [0.31, 0.50]
    Drawer.Content: [0.31, 0.49]
    BottomSheetScaffold: [0.30, 0.51]
    MenuPopupPlain: [0.28, 0.23]
    BottomSheet: [0.26, 0.50]
    ConfiguredBottomSheet · spark-catalog: [0.26, 0.03]
    ConfiguredBottomSheet · spark-catalog: [0.26, 0.03]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PopoverPopup](base-ui-react-popoverpopup.md) | @base-ui/react | React | 80.6 | Both are dialogs. Both can respond to keys and carry a label, and have a dialog that can show content. | Only this one can run in a set direction and react to focus. Only PopoverPopup has a dialog that can carry a description. |
| [Dialog.Content](../rhodist-pilot-spark-web/spark-ui-components-dialog-content.md) | @spark-ui/components | React | 81.6 | Both are dialogs. Both can respond to keys and carry a label, and have a dialog that can show content. | Only this one can run in a set direction and react to focus. Only Dialog.Content can carry a description and be hidden. |
| [Drawer.Content](../rhodist-pilot-spark-web/spark-ui-components-drawer-content.md) | @spark-ui/components | React | 81.0 | Both are dialogs. Both can respond to keys and carry a label, and have a dialog that can show content. | Only this one can run in a set direction and react to focus. Only Drawer.Content can carry a description and be hidden. |
| [BottomSheetScaffold](../rhodist-pilot-spark-android/spark-bottomsheetscaffold.md) | spark | Jetpack Compose | 82.1 | Both are dialogs. Both can carry a label, and have a dialog that can show content. | Only this one can run in a set direction, react to focus and respond to keys. Only BottomSheetScaffold can appear only sometimes, and has room for content in a dialog. |
| [MenuPopupPlain](base-ui-react-menupopupplain.md) | @base-ui/react | React | 64.9 | Both can run in a set direction, react to focus, respond to keys and carry a label. | Not found in MenuPopupPlain: what it is for. |
| [BottomSheet](../rhodist-pilot-spark-android/spark-bottomsheet.md) | spark | Jetpack Compose | 81.3 | Both are dialogs. Both have a dialog that can show content. | Only this one can run in a set direction, react to focus and respond to keys. Only BottomSheet can appear elsewhere on the page and appear only sometimes, and has room for content in a dialog. |
| [ConfiguredBottomSheet · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-configuredbottomsheet.md) | spark-catalog | Jetpack Compose | 51.1 | Both are dialogs. Both have a dialog that can show content. | Only this one can run in a set direction, react to focus and respond to keys. Only ConfiguredBottomSheet · spark-catalog can appear elsewhere on the page and appear only sometimes, and has room for content in a dialog. |
| [ConfiguredBottomSheet · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-configuredbottomsheet.md) | spark-catalog | Jetpack Compose | 52.8 | Both are dialogs. Both have a dialog that can show content. | Only this one can run in a set direction, react to focus and respond to keys. Only ConfiguredBottomSheet · spark-catalog can appear elsewhere on the page and appear only sometimes, and has room for content in a dialog. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
