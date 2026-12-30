---
name: ComboboxClear
repository: mui/base-ui
source: combobox/clear/ComboboxClear.mjs
framework: React
written or installed: installed
author: MUI Team
score: 89.47
findings:
  - component description
  - few runtime dependencies
  - input defaults
  - null tolerance
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ComboboxClear

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxClear
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ComboboxClear"]{1.0000, 1.0000, 0.9167, 0.5714, 0.8572, 0.9750, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 36.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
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
    NzButton: [0.62, 0.32]
    ToastAction: [0.61, 0.43]
    AlertDialog.Action: [0.57, 0.35]
    AlertDialog.Cancel: [0.57, 0.35]
    AlertDialogAction: [0.57, 0.23]
    AlertDialogCancel: [0.57, 0.23]
    Button: [0.57, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxChipRemove](base-ui-react-comboboxchipremove.md) | @base-ui/react | React | 87.2 | Both are buttons. Both have a button that can take focus, show content and be pressed. | Only this one can appear only sometimes. Only ComboboxChipRemove has a button that can respond to keys. |
| [NzButton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbutton.md) | ng-zorro-antd | Angular | 78.8 | Both are buttons. Both can appear only sometimes, and have a button that can take focus, show content and be pressed. | Only NzButton has a button that can be disabled, and has text in a button and room for content in a button. |
| [ToastAction](base-ui-react-toastaction.md) | @base-ui/react | React | 85.5 | Both are buttons. Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has a button that can take focus. |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes, and has a button that can take focus. |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes, and has a button that can take focus. |
| [AlertDialogAction](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes, and has a button that can take focus. |
| [AlertDialogCancel](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes, and has a button that can take focus. |
| [Button](base-ui-react-button.md) | @base-ui/react | React | 88.5 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes, and has a button that can take focus. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
