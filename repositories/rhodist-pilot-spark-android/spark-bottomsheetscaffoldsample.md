---
name: BottomSheetScaffoldSample
repository: rhodist-pilot/spark-android
source: spark/src/samples/kotlin/com/adevinta/spark/samples/components/bottomsheet/BottomSheetScaffoldSample.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 69.09
findings:
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - pluralization
  - state coverage
  - style overrides
  - text overflow handling
  - translatable text
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# BottomSheetScaffoldSample

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BottomSheetScaffoldSample
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["BottomSheetScaffoldSample"]{1.0000, 0.5000, 0.4000, 0.8600, 0.3334, 1.0000, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title BottomSheetScaffoldSample
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BottomSheetScaffoldSample: [0.93, 0.50] radius: 8, color: #1a7f37
    WaPopover: [0.27, 0.56]
    BottomSheetScaffold: [0.24, 0.72]
    PopoverPopup: [0.20, 0.68]
    Drawer: [0.20, 0.44]
    DrawerBodyWrapper: [0.20, 0.37]
    NDialog: [0.20, 0.52]
    BottomSheet: [0.20, 0.70]
    ConfiguredBottomSheet: [0.20, 0.20]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaPopover](../rhodist-pilot-webawesome/awesome-me-webawesome-wapopover.md) | @awesome.me/webawesome | Lit | 72.7 | Both are dialogs. Both have a dialog. | Only WaPopover can be pressed and show content. |
| [BottomSheetScaffold](spark-bottomsheetscaffold.md) | spark | Jetpack Compose | 82.1 | Both are dialogs. Both have a dialog. | Only BottomSheetScaffold can carry a label, has a dialog that can show content, and has room for content in a dialog. |
| [PopoverPopup](../mui-base-ui/base-ui-react-popoverpopup.md) | @base-ui/react | React | 79.6 | Both are dialogs. Both have a dialog. | Only this one has a list in a dialog and text in a dialog. Only PopoverPopup has a dialog that can carry a description, respond to keys and carry a label. |
| [Drawer](../rhodist-pilot-naive-ui/naive-ui-drawer.md) | naive-ui | Vue | 65.7 | Both are dialogs. Both have a dialog. | Only Drawer can scroll and react to focus, and has a dialog that can hold focus until dismissed. |
| [DrawerBodyWrapper](../rhodist-pilot-naive-ui/naive-ui-drawerbodywrapper.md) | naive-ui | Vue | 61.0 | Both are dialogs. Both have a dialog. | Only DrawerBodyWrapper can scroll and react to focus, and has a dialog that can hold focus until dismissed. |
| [NDialog](../rhodist-pilot-naive-ui/naive-ui-ndialog.md) | naive-ui | Vue | 70.2 | Both are dialogs. Both have text in a dialog and a dialog. | Only this one has a list in a dialog. Only NDialog has a button that can react to focus and respond to keys, and has text that can be disabled. |
| [BottomSheet](spark-bottomsheet.md) | spark | Jetpack Compose | 81.3 | Both are dialogs. Both have a dialog. | Only this one has a list in a dialog and text in a dialog. Only BottomSheet can appear elsewhere on the page, has a dialog that can show content, and has room for content in a dialog. |
| [ConfiguredBottomSheet](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-configuredbottomsheet.md) | spark-catalog | Jetpack Compose | 51.1 | Both are dialogs. Both have a dialog. | Only this one has a list in a dialog and text in a dialog. Only ConfiguredBottomSheet can appear elsewhere on the page, has a dialog that can show content, and has room for content in a dialog. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
