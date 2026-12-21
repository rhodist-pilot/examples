---
name: ToastClose
repository: rhodist-pilot/primitives
source: packages/react/toast/src/toast.tsx
framework: React
written or installed: written
owner: none
score: 67.25
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.3.1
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
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ToastClose"]{1.0000, 1.0000, 0.8000, 0.0714, 0.5385, 0.5000, 0.6245, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeToast. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 12 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 29. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 797 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `toast.tsx:314`: Expected expression to be used

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.button"] --> c["ToastClose"]
  p1["Primitive.div"] --> c
  p2["ToastAnnounceExclude"] --> c
  c --> u0["ToastAction"]
```

**Components built on ToastClose**

- [ToastAction](radix-ui-react-toast-toastaction.md)

## Similarity

```mermaid
quadrantChart
    title ToastClose
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToastClose: [0.93, 0.50] radius: 8, color: #1a7f37
    ToastAction: [0.63, 0.43]
    AlertDialog.Action: [0.51, 0.72]
    AlertDialog.Cancel: [0.51, 0.72]
    AlertDialogAction: [0.51, 0.60]
    AlertDialogCancel: [0.51, 0.60]
    Button · base-ui/react: [0.51, 0.83]
    Button · playground-react: [0.51, 0.36]
    Button · repo/ssr-testing: [0.51, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToastAction](radix-ui-react-toast-toastaction.md) | @radix-ui/react-toast | React | 63.2 | Both can appear elsewhere on the page, and have a button that can show content and be pressed. | Only ToastAction can appear only sometimes. Not found in either: what it is for. |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both have a button that can show content and be pressed. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both have a button that can show content and be pressed. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [AlertDialogAction](radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have a button that can show content and be pressed. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [AlertDialogCancel](radix-ui-react-alert-dialog-alertdialogcancel.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have a button that can show content and be pressed. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [Button · @base-ui/react](../mui-base-ui/base-ui-react-button.md) | @base-ui/react | React | 87.0 | Both have a button that can show content and be pressed. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [Button · playground-react](../rhodist-pilot-headlessui/playground-react-button.md) | playground-react | React | 59.1 | Both have a button that can show content and be pressed. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [Button · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-button.md) | @repo/ssr-testing | React | 60.7 | Both have a button that can show content and be pressed. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
