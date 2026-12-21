---
name: FormSubmit
repository: rhodist-pilot/primitives
source: packages/react/form/src/form.tsx
framework: React
written or installed: written
owner: none
score: 73.7
findings:
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - AlertDialog.Action
  - AlertDialog.Cancel
  - AlertDialogAction
  - AlertDialogCancel
  - Button · @base-ui/react
  - Button · @repo/ssr-testing
  - Button · @repo/ssr-testing
  - Button · playground-react
component version: 0.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FormSubmit

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FormSubmit
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["FormSubmit"]{1.0000, 1.0000, 0.8000, 0.0714, 0.7000, 0.7857, 0.7550, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeForm. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 21. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 627 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `form.tsx:74`: Empty fallbacks in spreads are unnecessary
  - `form.tsx:119`: Empty fallbacks in spreads are unnecessary

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 20768 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.button"] --> c["FormSubmit"]
```

## Similarity

```mermaid
quadrantChart
    title FormSubmit
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FormSubmit: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Action: [0.80, 0.61]
    AlertDialog.Cancel: [0.80, 0.61]
    AlertDialogAction: [0.80, 0.49]
    AlertDialogCancel: [0.80, 0.49]
    Button · base-ui/react: [0.80, 0.72]
    Button · playground-react: [0.80, 0.26]
    Button · repo/ssr-testing: [0.80, 0.28]
    Button · repo/ssr-testing: [0.80, 0.28]
```

The most similar is AlertDialog.Action. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [AlertDialogAction](radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [AlertDialogCancel](radix-ui-react-alert-dialog-alertdialogcancel.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · @base-ui/react](../mui-base-ui/base-ui-react-button.md) | @base-ui/react | React | 87.0 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · playground-react](../rhodist-pilot-headlessui/playground-react-button.md) | playground-react | React | 59.1 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-button.md) | @repo/ssr-testing | React | 60.7 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-button.md) | @repo/ssr-testing | React | 60.7 | Both are buttons. Both have a button that can show content and be pressed. | — |
