---
name: ToastClose
repository: rhodist-pilot/primitives
source: packages/react/toast/src/toast.tsx
framework: React
written or installed: written
owner: none
score: 68.6
findings:
  - accessibility tests
  - component description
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
rhodist version: source-253f0ffe9790
---

# ToastClose

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToastClose
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ToastClose"]{1.0000, 1.0000, 0.8000, 0.0714, 0.5385, 0.5000, 0.6245, 1.0000, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeToast. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 12 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 29 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 797 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `toast.tsx:314`: Expected expression to be used

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
    ToastAction: [0.63, 0.41]
    AlertDialog.Action: [0.51, 0.70]
    AlertDialog.Cancel: [0.51, 0.70]
    AlertDialogAction: [0.51, 0.58]
    AlertDialogCancel: [0.51, 0.58]
    Button · base-ui/react: [0.51, 0.83]
    Button · playground-react: [0.51, 0.34]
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
| [Button · @base-ui/react](../mui-base-ui/base-ui-react-button.md) | @base-ui/react | React | 88.5 | Both have a button that can show content and be pressed. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [Button · playground-react](../rhodist-pilot-headlessui/playground-react-button.md) | playground-react | React | 59.1 | Both have a button that can show content and be pressed. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [Button · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-button.md) | @repo/ssr-testing | React | 62.0 | Both have a button that can show content and be pressed. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
