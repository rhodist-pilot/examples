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
rhodist version: source-104857db1256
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

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title BottomSheetScaffoldSample
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BottomSheetScaffoldSample: [0.93, 0.50] radius: 8, color: #1a7f37
    WaPopover: [0.27, 0.56]
    BottomSheetScaffold: [0.24, 0.72]
    PopoverPopup: [0.20, 0.69]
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
| [PopoverPopup](../mui-base-ui/base-ui-react-popoverpopup.md) | @base-ui/react | React | 80.6 | Both are dialogs. Both have a dialog. | Only this one has a list in a dialog and text in a dialog. Only PopoverPopup has a dialog that can carry a description, respond to keys and carry a label. |
| [Drawer](../rhodist-pilot-naive-ui/naive-ui-drawer.md) | naive-ui | Vue | 65.7 | Both are dialogs. Both have a dialog. | Only Drawer can scroll and react to focus, and has a dialog that can hold focus until dismissed. |
| [DrawerBodyWrapper](../rhodist-pilot-naive-ui/naive-ui-drawerbodywrapper.md) | naive-ui | Vue | 61.0 | Both are dialogs. Both have a dialog. | Only DrawerBodyWrapper can scroll and react to focus, and has a dialog that can hold focus until dismissed. |
| [NDialog](../rhodist-pilot-naive-ui/naive-ui-ndialog.md) | naive-ui | Vue | 70.2 | Both are dialogs. Both have text in a dialog and a dialog. | Only this one has a list in a dialog. Only NDialog has a button that can react to focus and respond to keys, and has text that can be disabled. |
| [BottomSheet](spark-bottomsheet.md) | spark | Jetpack Compose | 81.3 | Both are dialogs. Both have a dialog. | Only this one has a list in a dialog and text in a dialog. Only BottomSheet can appear elsewhere on the page, has a dialog that can show content, and has room for content in a dialog. |
| [ConfiguredBottomSheet](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-configuredbottomsheet.md) | spark-catalog | Jetpack Compose | 51.1 | Both are dialogs. Both have a dialog. | Only this one has a list in a dialog and text in a dialog. Only ConfiguredBottomSheet can appear elsewhere on the page, has a dialog that can show content, and has room for content in a dialog. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
