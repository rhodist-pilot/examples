---
name: TransitionRoot
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/transitions/transition.ts
framework: Vue
written or installed: written
owner: none
score: 76.37
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - few inputs
  - input documentation
  - simple functions
  - small files
  - state coverage
  - style overrides
  - usage examples
  - usage guidance
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TransitionRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TransitionRoot
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TransitionRoot"]{1.0000, 0.9286, 0.0714, 0.6154, 1.0000, 0.7578, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, show, unmount, appear, enter, enterFrom, enterTo, entered, leave, leaveFrom, leaveTo, onBeforeEnter, onAfterEnter, onBeforeLeave, onAfterLeave. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 27 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 407 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["TransitionRoot"] --> u0["Dialog"]
  c --> u1["Disclosure"]
  c --> u2["SlideOver"]
```

**Components built on TransitionRoot**

- [Dialog](playground-vue-dialog.md)
- [Disclosure](playground-vue-disclosure.md)
- [SlideOver](playground-vue-slideover.md)

## Similarity

```mermaid
quadrantChart
    title TransitionRoot
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TransitionRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.14, 0.43]
    Affix: [0.14, 0.32]
    Ai: [0.14, 0.68]
    AlertDescription: [0.14, 0.15]
    AlertDialog: [0.14, 0.41]
    AlertDialog.Body: [0.14, 0.54]
    AlertDialogProvider: [0.14, 0.62]
    AnimatedButtons: [0.14, 0.27]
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

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
