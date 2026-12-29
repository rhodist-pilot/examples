---
name: TransitionChild
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/transitions/transition.ts
framework: Vue
written or installed: written
owner: none
score: 78.78
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - few inputs
  - input documentation
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TransitionChild

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TransitionChild
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TransitionChild"]{1.0000, 0.9286, 0.0714, 0.6154, 1.0000, 0.7578, 1.0000, 1.0000, 1.0000, 1.0000}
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

#### Code Quality

- **Complexity.** One function has 27 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 407 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 7 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `transition.ts:346`: Variable 'enter' is declared but never used. Unused variables should start with a '\_'.
  - `transition.ts:347`: Variable 'enterFrom' is declared but never used. Unused variables should start with a '\_'.
  - `transition.ts:348`: Variable 'enterTo' is declared but never used. Unused variables should start with a '\_'.
  - `transition.ts:349`: Variable 'entered' is declared but never used. Unused variables should start with a '\_'.
  - `transition.ts:350`: Variable 'leave' is declared but never used. Unused variables should start with a '\_'.
  - `transition.ts:351`: Variable 'leaveFrom' is declared but never used. Unused variables should start with a '\_'.
  - `transition.ts:352`: Variable 'leaveTo' is declared but never used. Unused variables should start with a '\_'.

#### API Design

- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["TransitionChild"] --> u0["Dialog"]
  c --> u1["SlideOver"]
```

**Components built on TransitionChild**

- [Dialog](playground-vue-dialog.md)
- [SlideOver](playground-vue-slideover.md)

## Similarity

```mermaid
quadrantChart
    title TransitionChild
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TransitionChild: [0.93, 0.50] radius: 8, color: #1a7f37
    A · docs: [0.03, 0.25]
    A · naive-ui: [0.03, 0.39]
    A11yAccordion: [0.03, 0.18]
    A11yAlertDialog: [0.03, 0.18]
    A11yAvatar: [0.03, 0.13]
    A11yBadge: [0.03, 0.18]
    A11yBreadcrumb: [0.03, 0.18]
    A11yButton: [0.03, 0.18]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A · docs](../rhodist-pilot-bits-ui/docs-a.md) | docs | Svelte | 63.6 | — | Only A · docs has a link that can open somewhere else, show content and go somewhere. Not found in this one: what it is for and what it is made of. |
| [A · naive-ui](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | — | Only A · naive-ui can show content. Not found in this one: what it is for and what it is made of. Not found in A · naive-ui: what it is for. |
| [A11yAccordion](../rhodist-pilot-spark-web/spark-a11yaccordion.md) | spark | React | 59.7 | — | Only A11yAccordion has a region that can carry a label, and has a button that can control another part and open and close. Not found in this one: what it is for and what it is made of. |
| [A11yAlertDialog](../rhodist-pilot-spark-web/spark-a11yalertdialog.md) | spark | React | 59.7 | — | Only A11yAlertDialog has an alert dialog that can show content, has text that can control another part, and has a region that can show content. Not found in this one: what it is for and what it is made of. |
| [A11yAvatar](../rhodist-pilot-spark-web/spark-a11yavatar.md) | spark | React | 56.8 | — | Only A11yAvatar has a status that can carry a label and show content, and has an image that can be hidden. Not found in this one: what it is for and what it is made of. |
| [A11yBadge](../rhodist-pilot-spark-web/spark-a11ybadge.md) | spark | React | 59.7 | — | Only A11yBadge has a status that can carry a label and show content, and has a button that can announce changes. Not found in this one: what it is for and what it is made of. |
| [A11yBreadcrumb](../rhodist-pilot-spark-web/spark-a11ybreadcrumb.md) | spark | React | 59.7 | — | Only A11yBreadcrumb has a link that can mark the current item, has a navigation that can carry a label, and has a list that can show content. Not found in this one: what it is for and what it is made of. |
| [A11yButton](../rhodist-pilot-spark-web/spark-a11ybutton.md) | spark | React | 59.7 | — | Only A11yButton has a button that can announce changes, show that it is busy and be disabled. Not found in this one: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
