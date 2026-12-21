---
name: ComboboxClear
repository: mui/base-ui
source: combobox/clear/ComboboxClear.mjs
framework: React
written or installed: installed
author: MUI Team
score: 87.92
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input defaults
  - null tolerance
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ComboboxClear

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxClear
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ComboboxClear"]{1.0000, 1.0000, 0.9167, 0.5714, 0.8572, 0.9750, 1.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 36139 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `ComboboxClear.mjs:28`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxClear.mjs:29`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxClear.mjs:33`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

## Similarity

```mermaid
quadrantChart
    title ComboboxClear
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxClear: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxChipRemove: [0.64, 0.46]
    NzButton: [0.62, 0.35]
    ToastAction: [0.61, 0.43]
    AlertDialog.Action: [0.57, 0.38]
    AlertDialog.Cancel: [0.57, 0.38]
    AlertDialogAction: [0.57, 0.26]
    AlertDialogCancel: [0.57, 0.26]
    Button: [0.57, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxChipRemove](base-ui-react-comboboxchipremove.md) | @base-ui/react | React | 85.7 | Both are buttons. Both have a button that can take focus, show content and be pressed. | Only this one can appear only sometimes. Only ComboboxChipRemove has a button that can respond to keys. |
| [NzButton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbutton.md) | ng-zorro-antd | Angular | 78.8 | Both are buttons. Both can appear only sometimes, and have a button that can take focus, show content and be pressed. | Only NzButton has a button that can be disabled, and has text in a button and room for content in a button. |
| [ToastAction](base-ui-react-toastaction.md) | @base-ui/react | React | 84.0 | Both are buttons. Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has a button that can take focus. |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes, and has a button that can take focus. |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes, and has a button that can take focus. |
| [AlertDialogAction](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes, and has a button that can take focus. |
| [AlertDialogCancel](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes, and has a button that can take focus. |
| [Button](base-ui-react-button.md) | @base-ui/react | React | 87.0 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes, and has a button that can take focus. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
