---
name: Button
repository: mui/base-ui
source: button/Button.mjs
framework: React
written or installed: installed
author: MUI Team
score: 88.54
findings:
  - component description
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
very similar components:
  - AlertDialog.Action
  - AlertDialog.Cancel
  - AlertDialogAction
  - AlertDialogCancel
  - Button · @repo/ssr-testing
  - Button · @repo/ssr-testing
  - Button · playground-react
  - Dialog.Close
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Button

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Button"]{1.0000, 1.0000, 0.9167, 0.4762, 0.8572, 1.0000, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: disabled. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Button.mjs:14`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `Button.mjs:15`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `Button.mjs:19`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

## Similarity

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Button · base-ui/react: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Action: [0.80, 0.37]
    AlertDialog.Cancel: [0.80, 0.37]
    AlertDialogAction: [0.80, 0.25]
    AlertDialogCancel: [0.80, 0.25]
    Button · playground-react: [0.80, 0.03]
    Button · repo/ssr-testing: [0.80, 0.06]
    Button · repo/ssr-testing: [0.80, 0.06]
    Dialog.Close: [0.80, 0.37]
```

The most similar is AlertDialog.Action. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [AlertDialogAction](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [AlertDialogCancel](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · playground-react](../rhodist-pilot-headlessui/playground-react-button.md) | playground-react | React | 59.1 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-button.md) | @repo/ssr-testing | React | 62.0 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-button.md) | @repo/ssr-testing | React | 62.0 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Dialog.Close](../rhodist-pilot-spark-web/spark-ui-components-dialog-close.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | — |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
