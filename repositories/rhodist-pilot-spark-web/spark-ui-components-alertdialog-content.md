---
name: AlertDialog.Content
repository: rhodist-pilot/spark-web
source: packages/components/src/alert-dialog/AlertDialogContent.tsx
framework: React
written or installed: written
owner: none
score: 77.36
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

# AlertDialog.Content

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AlertDialog.Content
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["AlertDialog.Content"]{1.0000, 1.0000, 0.8333, 0.5625, 0.7000, 0.1667, 0.9167, 0.8819, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 320.4 KB of code from outside its repository, mostly from @base-ui/react, @base-ui/utils, use-sync-external-store. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, className, initialFocus. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseAlertDialog.Popup"] --> c["AlertDialog.Content"]
  c --> u0["A11yAlertDialog"]
```

**Components built on AlertDialog.Content**

- [A11yAlertDialog](spark-a11yalertdialog.md)

## Similarity

```mermaid
quadrantChart
    title AlertDialog.Content
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AlertDialog.Content: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogContent: [0.32, 0.52]
    AlertDialog: [0.30, 0.59]
    SparkAlertDialog: [0.30, 0.39]
    Dialog.Content: [0.26, 0.57]
    DialogPopup: [0.26, 0.50]
    Drawer.Content: [0.26, 0.56]
    DrawerPopup: [0.26, 0.46]
    PopoverPopup: [0.22, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogContent](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogcontent.md) | @radix-ui/react-alert-dialog | React | 78.4 | Both are alert dialogs. Both can respond to keys, and have an alert dialog that can show content. | Only this one can carry a description, be hidden and carry a label. Only AlertDialogContent can take focus and appear only sometimes. |
| [AlertDialog](../rhodist-pilot-spark-android/spark-alertdialog.md) | spark | Jetpack Compose | 83.0 | Both are alert dialogs. Both have an alert dialog that can show content. | Only this one can carry a description, respond to keys and be hidden. Only AlertDialog has room for content in an alert dialog. |
| [SparkAlertDialog](../rhodist-pilot-spark-android/spark-sparkalertdialog.md) | spark | Jetpack Compose | 70.5 | Both are alert dialogs. Both have an alert dialog that can show content. | Only this one can carry a description, respond to keys and be hidden. Only SparkAlertDialog has room for content in an alert dialog. |
| [Dialog.Content](spark-ui-components-dialog-content.md) | @spark-ui/components | React | 81.6 | Both can carry a description, respond to keys, be hidden and carry a label. | This one is an alert dialog and Dialog.Content is a dialog. |
| [DialogPopup](../mui-base-ui/base-ui-react-dialogpopup.md) | @base-ui/react | React | 77.3 | Both can carry a description, respond to keys, be hidden and carry a label. | Not found in DialogPopup: what it is for. |
| [Drawer.Content](spark-ui-components-drawer-content.md) | @spark-ui/components | React | 81.0 | Both can carry a description, respond to keys, be hidden and carry a label. | This one is an alert dialog and Drawer.Content is a dialog. |
| [DrawerPopup](../mui-base-ui/base-ui-react-drawerpopup.md) | @base-ui/react | React | 74.7 | Both can carry a description, respond to keys, be hidden and carry a label. | Not found in DrawerPopup: what it is for. |
| [PopoverPopup](../mui-base-ui/base-ui-react-popoverpopup.md) | @base-ui/react | React | 80.6 | Both can carry a description, respond to keys, carry a label and show content. | This one is an alert dialog and PopoverPopup is a dialog. Only this one can be hidden, and has an alert dialog that can show content. |
