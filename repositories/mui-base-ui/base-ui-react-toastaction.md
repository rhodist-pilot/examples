---
name: ToastAction
repository: mui/base-ui
source: toast/action/ToastAction.mjs
framework: React
written or installed: installed
author: MUI Team
score: 83.96
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
very similar components:
  - AlertDialog.Action
  - AlertDialog.Cancel
  - AlertDialogAction · @radix-ui/react-alert-dialog
  - AlertDialogAction · bits-ui
  - AlertDialogCancel · @radix-ui/react-alert-dialog
  - AlertDialogCancel · bits-ui
  - Button
  - ComboboxTrigger
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ToastAction

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToastAction
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ToastAction"]{1.0000, 1.0000, 0.8400, 0.4571, 0.8572, 1.0000, 1.0000, 0.2000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `ToastAction.mjs:17`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ToastAction.mjs:18`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ToastAction.mjs:19`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

## Similarity

```mermaid
quadrantChart
    title ToastAction
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToastAction: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogAction · bits-ui: [0.75, 0.19]
    AlertDialogCancel · bits-ui: [0.75, 0.21]
    ComboboxTrigger: [0.75, 0.21]
    AlertDialog.Action: [0.75, 0.44]
    AlertDialog.Cancel: [0.75, 0.44]
    AlertDialogAction · radix-ui/react-alert-dialog: [0.75, 0.32]
    AlertDialogCancel · radix-ui/react-alert-dialog: [0.75, 0.32]
    Button: [0.75, 0.55]
```

The most similar is AlertDialogAction · bits-ui. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogAction · bits-ui](../rhodist-pilot-bits-ui/bits-ui-alertdialogaction.md) | bits-ui | Svelte | 65.6 | Both are buttons. Both can appear only sometimes, and have a button that can show content and be pressed. | Only AlertDialogAction · bits-ui has room for content in a button and room for content. |
| [AlertDialogCancel · bits-ui](../rhodist-pilot-bits-ui/bits-ui-alertdialogcancel.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both can appear only sometimes, and have a button that can show content and be pressed. | Only AlertDialogCancel · bits-ui has room for content in a button and room for content. |
| [ComboboxTrigger](../rhodist-pilot-bits-ui/bits-ui-comboboxtrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both can appear only sometimes, and have a button that can show content and be pressed. | Only ComboboxTrigger has room for content in a button and room for content. |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes. |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes. |
| [AlertDialogAction · @radix-ui/react-alert-dialog](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes. |
| [AlertDialogCancel · @radix-ui/react-alert-dialog](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes. |
| [Button](base-ui-react-button.md) | @base-ui/react | React | 87.0 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
