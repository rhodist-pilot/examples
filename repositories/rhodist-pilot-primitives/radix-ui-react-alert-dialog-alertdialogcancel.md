---
name: AlertDialogCancel
repository: rhodist-pilot/primitives
source: packages/react/alert-dialog/src/alert-dialog.tsx
framework: React
written or installed: written
owner: none
score: 73.31
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - AlertDialog.Action
  - AlertDialog.Cancel
  - AlertDialogAction
  - Button · @base-ui/react
  - Button · @repo/ssr-testing
  - Button · @repo/ssr-testing
  - Button · playground-react
  - Dialog.Close
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# AlertDialogCancel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AlertDialogCancel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["AlertDialogCancel"]{1.0000, 0.8000, 0.0714, 0.7000, 0.8572, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeAlertDialog. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 48.0 KB of code from outside its repository, most of it from tslib, react-remove-scroll, react-remove-scroll-bar. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DialogPrimitive.Close"] --> c["AlertDialogCancel"]
```

## Similarity

```mermaid
quadrantChart
    title AlertDialogCancel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AlertDialogCancel: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Action: [0.80, 0.62]
    AlertDialog.Cancel: [0.80, 0.62]
    AlertDialogAction: [0.80, 0.50]
    Button · base-ui/react: [0.80, 0.75]
    Button · playground-react: [0.80, 0.26]
    Button · repo/ssr-testing: [0.80, 0.31]
    Button · repo/ssr-testing: [0.80, 0.31]
    Dialog.Close: [0.80, 0.62]
```

The most similar is AlertDialog.Action. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [AlertDialogAction](radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · @base-ui/react](../mui-base-ui/base-ui-react-button.md) | @base-ui/react | React | 88.5 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · playground-react](../rhodist-pilot-headlessui/playground-react-button.md) | playground-react | React | 59.1 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-button.md) | @repo/ssr-testing | React | 62.0 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-button.md) | @repo/ssr-testing | React | 62.0 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Dialog.Close](../rhodist-pilot-spark-web/spark-ui-components-dialog-close.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | — |
