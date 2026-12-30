---
name: OpenClosedProvider
repository: rhodist-pilot/headlessui
source: packages/@headlessui-react/src/internal/open-closed.tsx
framework: React
written or installed: written
owner: none
score: 68.2
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.2.10
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# OpenClosedProvider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title OpenClosedProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["OpenClosedProvider"]{1.0000, 0.8000, 0.0714, 0.0000, 0.8572, 1.0000, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Context.Provider"] --> c["OpenClosedProvider"]
  c --> u0["Combobox"]
  c --> u1["Disclosure"]
  c --> u2["Listbox"]
  c --> u3["Menu"]
  c --> u4["Popover"]
  c --> u5["Transition"]
  c --> u6["TransitionChild"]
```

**Components built on OpenClosedProvider**

- [Combobox](headlessui-react-combobox.md)
- [Disclosure](headlessui-react-disclosure.md)
- [Listbox](headlessui-react-listbox.md)
- [Menu](headlessui-react-menu.md)
- [Popover](headlessui-react-popover.md)
- [Transition](headlessui-react-transition.md)
- [TransitionChild](headlessui-react-transitionchild.md)

## Similarity

```mermaid
quadrantChart
    title OpenClosedProvider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    OpenClosedProvider: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.14, 0.57]
    Affix: [0.14, 0.46]
    Ai: [0.14, 0.81]
    AlertDescription: [0.14, 0.29]
    AlertDialog: [0.14, 0.54]
    AlertDialog.Body: [0.14, 0.67]
    AlertDialogProvider: [0.14, 0.76]
    AnimatedButtons: [0.14, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Ai](../rhodist-pilot-spark-android/spark-ai.md) | spark | Jetpack Compose | 87.0 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDescription](../rhodist-pilot-bits-ui/docs-alertdescription.md) | docs | Svelte | 55.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialog.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog.Body](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-body.md) | @spark-ui/components | React | 78.6 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogProvider](../rhodist-pilot-spark-web/spark-ui-components-alertdialogprovider.md) | @spark-ui/components | React | 83.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedButtons](../rhodist-pilot-spark-web/spark-animatedbuttons.md) | spark | React | 62.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
