---
name: Dialog.Content
repository: rhodist-pilot/spark-web
source: packages/components/src/dialog/DialogContent.tsx
framework: React
written or installed: written
owner: none
score: 81.62
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Dialog.Content

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dialog.Content
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Dialog.Content"]{1.0000, 1.0000, 0.9167, 0.6250, 0.7000, 0.1667, 0.9167, 0.8819, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 319.4 KB of code from outside its repository, mostly from @base-ui/react, @base-ui/utils, use-sync-external-store. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, className, size. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseDialog.Popup"] --> c["Dialog.Content"]
  c --> u0["A11yDialog"]
  c --> u1["ComboboxWithinDialog"]
  c --> u2["DialogForm"]
  c --> u3["DropdownWithinDialog"]
```

**Components built on Dialog.Content**

- [A11yDialog](spark-a11ydialog.md)
- [ComboboxWithinDialog](spark-comboboxwithindialog.md)
- [DialogForm](spark-dialogform.md)
- [DropdownWithinDialog](spark-dropdownwithindialog.md)

## Similarity

```mermaid
quadrantChart
    title Dialog.Content
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dialog.Content: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverPopup: [0.50, 0.48]
    Drawer.Content: [0.47, 0.49]
    BottomSheetScaffold: [0.31, 0.51]
    MenuFilterPopup: [0.31, 0.50]
    Dialog: [0.27, 0.49]
    BottomSheet: [0.26, 0.50]
    ConfiguredBottomSheet · spark-catalog: [0.26, 0.03]
    ConfiguredBottomSheet · spark-catalog: [0.26, 0.03]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PopoverPopup](../mui-base-ui/base-ui-react-popoverpopup.md) | @base-ui/react | React | 80.6 | Both are dialogs. Both can carry a description, respond to keys and carry a label, and have a dialog that can show content. | Only this one can be hidden. |
| [Drawer.Content](spark-ui-components-drawer-content.md) | @spark-ui/components | React | 81.0 | Both are dialogs. Both can carry a description, respond to keys and be hidden, and have a dialog that can show content. | — |
| [BottomSheetScaffold](../rhodist-pilot-spark-android/spark-bottomsheetscaffold.md) | spark | Jetpack Compose | 82.1 | Both are dialogs. Both can carry a label, and have a dialog that can show content. | Only this one can carry a description, respond to keys and be hidden. Only BottomSheetScaffold can appear only sometimes, and has room for content in a dialog. |
| [MenuFilterPopup](../mui-base-ui/base-ui-react-menufilterpopup.md) | @base-ui/react | React | 81.4 | Both are dialogs. Both can respond to keys and carry a label, and have a dialog that can show content. | Only this one can carry a description and be hidden. Only MenuFilterPopup can run in a set direction and react to focus. |
| [Dialog](../rhodist-pilot-acme-design-system/acme-react-dialog.md) | @acme/react | React | 81.1 | Both are dialogs. Both can respond to keys, be hidden, carry a label and show content. | Only this one can carry a description. Only Dialog has a button that can show that it is busy, be disabled and be pressed. |
| [BottomSheet](../rhodist-pilot-spark-android/spark-bottomsheet.md) | spark | Jetpack Compose | 81.3 | Both are dialogs. Both have a dialog that can show content. | Only this one can carry a description, respond to keys and be hidden. Only BottomSheet can appear elsewhere on the page and appear only sometimes, and has room for content in a dialog. |
| [ConfiguredBottomSheet · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-configuredbottomsheet.md) | spark-catalog | Jetpack Compose | 51.1 | Both are dialogs. Both have a dialog that can show content. | Only this one can carry a description, respond to keys and be hidden. Only ConfiguredBottomSheet · spark-catalog can appear elsewhere on the page and appear only sometimes, and has room for content in a dialog. |
| [ConfiguredBottomSheet · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-configuredbottomsheet.md) | spark-catalog | Jetpack Compose | 52.8 | Both are dialogs. Both have a dialog that can show content. | Only this one can carry a description, respond to keys and be hidden. Only ConfiguredBottomSheet · spark-catalog can appear elsewhere on the page and appear only sometimes, and has room for content in a dialog. |
