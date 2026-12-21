---
name: ToastClose
repository: mui/base-ui
source: toast/close/ToastClose.mjs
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
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ToastClose

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToastClose
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ToastClose"]{1.0000, 1.0000, 0.8400, 0.4571, 0.8572, 1.0000, 1.0000, 0.2000, 0.7500, 1.0000}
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
  - `ToastClose.mjs:17`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ToastClose.mjs:18`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ToastClose.mjs:19`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  c["ToastClose"] --> u0["Toast"]
```

**Components built on ToastClose**

- [Toast](../rhodist-pilot-spark-web/spark-ui-components-toast.md)

## Similarity

```mermaid
quadrantChart
    title ToastClose
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToastClose: [0.93, 0.50] radius: 8, color: #1a7f37
    Button: [0.67, 0.03]
    Popover: [0.51, 0.06]
    TooltipTrigger: [0.49, 0.31]
    PasswordToggleFieldToggle: [0.48, 0.37]
    PopoverButton: [0.48, 0.43]
    AlertDialog.Action: [0.47, 0.44]
    AlertDialog.Cancel: [0.47, 0.44]
    AlertDialogAction: [0.47, 0.32]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-roving-focus-client-button.md) | @repo/ssr-testing | React | 46.4 | Both are buttons. Both have a button that can react to focus, show content and be pressed. | Only this one has a button that can be hidden. |
| [Popover](../rhodist-pilot-headlessui/playground-vue-popover.md) | playground-vue | Vue | 57.5 | Both can be pressed, and have a button that can be hidden and react to focus. | Only Popover can appear elsewhere on the page and appear only sometimes. Not found in Popover: what it is for. |
| [TooltipTrigger](../rhodist-pilot-primitives/radix-ui-react-tooltip-tooltiptrigger.md) | @radix-ui/react-tooltip | React | 72.3 | Both are buttons. Both have a button that can react to focus, show content and be pressed. | Only this one has a button that can be hidden. Only TooltipTrigger can appear only sometimes, and has a button that can carry a description and react to hover. |
| [PasswordToggleFieldToggle](../rhodist-pilot-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldtoggle.md) | @radix-ui/react-password-toggle-field | React | 76.1 | Both are buttons. Both have a button that can be hidden, show content and be pressed. | Only this one has a button that can react to focus. Only PasswordToggleFieldToggle has a button that can control another part and carry a label, and has room for content in a button. |
| [PopoverButton](../rhodist-pilot-headlessui/headlessui-vue-popoverbutton.md) | @headlessui/vue | Vue | 79.9 | Both are buttons. Both can be hidden and show content, and have a button that can react to focus. | Only this one has a button that can be hidden, show content and be pressed. Only PopoverButton can appear only sometimes. Not found in PopoverButton: what it is made of. |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | Only this one has a button that can be hidden and react to focus. |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | Only this one has a button that can be hidden and react to focus. |
| [AlertDialogAction](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | Only this one has a button that can be hidden and react to focus. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
