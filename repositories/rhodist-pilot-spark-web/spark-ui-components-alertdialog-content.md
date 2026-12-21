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
rhodist version: source-42e1f44fabbe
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

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 320.4 KB of code from outside its repository, most of it from @base-ui/react, @base-ui/utils, use-sync-external-store. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, className, initialFocus. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
    DialogPopup: [0.26, 0.48]
    Drawer.Content: [0.26, 0.56]
    DrawerPopup: [0.26, 0.44]
    PopoverPopup: [0.22, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogContent](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogcontent.md) | @radix-ui/react-alert-dialog | React | 78.4 | Both are alert dialogs. Both can respond to keys, and have an alert dialog that can show content. | Only this one can carry a description, be hidden and carry a label. Only AlertDialogContent can take focus and appear only sometimes. |
| [AlertDialog](../rhodist-pilot-spark-android/spark-alertdialog.md) | spark | Jetpack Compose | 83.0 | Both are alert dialogs. Both have an alert dialog that can show content. | Only this one can carry a description, respond to keys and be hidden. Only AlertDialog has room for content in an alert dialog. |
| [SparkAlertDialog](../rhodist-pilot-spark-android/spark-sparkalertdialog.md) | spark | Jetpack Compose | 70.5 | Both are alert dialogs. Both have an alert dialog that can show content. | Only this one can carry a description, respond to keys and be hidden. Only SparkAlertDialog has room for content in an alert dialog. |
| [Dialog.Content](spark-ui-components-dialog-content.md) | @spark-ui/components | React | 81.6 | Both can carry a description, respond to keys, be hidden and carry a label. | This one is an alert dialog and Dialog.Content is a dialog. |
| [DialogPopup](../mui-base-ui/base-ui-react-dialogpopup.md) | @base-ui/react | React | 76.4 | Both can carry a description, respond to keys, be hidden and carry a label. | Not found in DialogPopup: what it is for. |
| [Drawer.Content](spark-ui-components-drawer-content.md) | @spark-ui/components | React | 81.0 | Both can carry a description, respond to keys, be hidden and carry a label. | This one is an alert dialog and Drawer.Content is a dialog. |
| [DrawerPopup](../mui-base-ui/base-ui-react-drawerpopup.md) | @base-ui/react | React | 73.8 | Both can carry a description, respond to keys, be hidden and carry a label. | Not found in DrawerPopup: what it is for. |
| [PopoverPopup](../mui-base-ui/base-ui-react-popoverpopup.md) | @base-ui/react | React | 79.6 | Both can carry a description, respond to keys, carry a label and show content. | This one is an alert dialog and PopoverPopup is a dialog. Only this one can be hidden, and has an alert dialog that can show content. |
