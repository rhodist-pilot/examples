---
name: PopoverPopup
repository: mui/base-ui
source: popover/popup/PopoverPopup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 79.59
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
  - semantic elements
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# PopoverPopup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PopoverPopup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["PopoverPopup"]{0.7500, 1.0000, 0.8000, 0.5714, 0.8572, 0.9167, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 87365 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11007 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `PopoverPopup.mjs:27`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `PopoverPopup.mjs:28`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `PopoverPopup.mjs:29`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  p0["ClosePartContext.Provider"] --> c["PopoverPopup"]
  p1["FloatingFocusManager"] --> c
```

## Similarity

```mermaid
quadrantChart
    title PopoverPopup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PopoverPopup: [0.93, 0.50] radius: 8, color: #1a7f37
    Dialog.Content: [0.50, 0.53]
    Drawer.Content: [0.50, 0.52]
    BottomSheetScaffold: [0.38, 0.54]
    Dialog: [0.36, 0.53]
    BottomSheet: [0.33, 0.53]
    ConfiguredBottomSheet · spark-catalog: [0.33, 0.03]
    ConfiguredBottomSheet · spark-catalog: [0.33, 0.05]
    SparkModalBottomSheet: [0.33, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Dialog.Content](../rhodist-pilot-spark-web/spark-ui-components-dialog-content.md) | @spark-ui/components | React | 81.6 | Both are dialogs. Both can carry a description, respond to keys and carry a label, and have a dialog that can show content. | Only Dialog.Content can be hidden. |
| [Drawer.Content](../rhodist-pilot-spark-web/spark-ui-components-drawer-content.md) | @spark-ui/components | React | 81.0 | Both are dialogs. Both can carry a description, respond to keys and carry a label, and have a dialog that can show content. | Only Drawer.Content can be hidden. |
| [BottomSheetScaffold](../rhodist-pilot-spark-android/spark-bottomsheetscaffold.md) | spark | Jetpack Compose | 82.1 | Both are dialogs. Both can carry a label, and have a dialog that can show content. | Only this one has a dialog that can carry a description and respond to keys. Only BottomSheetScaffold can appear only sometimes, and has room for content in a dialog. |
| [Dialog](../rhodist-pilot-acme-design-system/acme-react-dialog.md) | @acme/react | React | 81.1 | Both are dialogs. Both can show content, and have a dialog that can respond to keys and carry a label. | Only this one has a dialog that can carry a description. Only Dialog has a button that can show that it is busy, has a heading that can show content, and has text that can be hidden. |
| [BottomSheet](../rhodist-pilot-spark-android/spark-bottomsheet.md) | spark | Jetpack Compose | 81.3 | Both are dialogs. Both have a dialog that can show content. | Only this one has a dialog that can carry a description, respond to keys and carry a label. Only BottomSheet can appear elsewhere on the page and appear only sometimes, and has room for content in a dialog. |
| [ConfiguredBottomSheet · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-configuredbottomsheet.md) | spark-catalog | Jetpack Compose | 51.1 | Both are dialogs. Both have a dialog that can show content. | Only this one has a dialog that can carry a description, respond to keys and carry a label. Only ConfiguredBottomSheet · spark-catalog can appear elsewhere on the page and appear only sometimes, and has room for content in a dialog. |
| [ConfiguredBottomSheet · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-configuredbottomsheet.md) | spark-catalog | Jetpack Compose | 52.8 | Both are dialogs. Both have a dialog that can show content. | Only this one has a dialog that can carry a description, respond to keys and carry a label. Only ConfiguredBottomSheet · spark-catalog can appear elsewhere on the page and appear only sometimes, and has room for content in a dialog. |
| [SparkModalBottomSheet](../rhodist-pilot-spark-android/spark-sparkmodalbottomsheet.md) | spark | Jetpack Compose | 71.9 | Both are dialogs. Both have a dialog that can show content. | Only this one has a dialog that can carry a description, respond to keys and carry a label. Only SparkModalBottomSheet can appear elsewhere on the page and appear only sometimes, and has room for content in a dialog. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
