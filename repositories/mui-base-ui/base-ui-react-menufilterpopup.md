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
rhodist version: source-28849daf2d67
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

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, id. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 98889 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 12227 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
