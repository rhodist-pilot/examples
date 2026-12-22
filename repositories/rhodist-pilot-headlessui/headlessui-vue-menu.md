---
name: Menu
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/menu/menu.ts
framework: Vue
written or installed: written
owner: none
score: 79.92
findings:
  - component description
  - edge case coverage
  - element access
  - input documentation
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Menu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Menu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Menu"]{1.0000, 0.8000, 0.0714, 0.7400, 1.0000, 0.7928, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 22. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 506 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 39870 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 6314 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Menu · @headlessui/vue"] --> u0["Dialog"]
  c --> u1["Menu · playground-vue"]
  c --> u2["MenuWithFloatingUi"]
  c --> u3["MenuWithPopper"]
  c --> u4["MenuWithTransition"]
  c --> u5["MenuWithTransitionAndPopper"]
  c --> u6["MultipleElements"]
```

**Components built on Menu**

- [Dialog](playground-vue-dialog.md)
- [Menu · playground-vue](playground-vue-menu.md)
- [MenuWithFloatingUi](playground-vue-menuwithfloatingui.md)
- [MenuWithPopper](playground-vue-menuwithpopper.md)
- [MenuWithTransition](playground-vue-menuwithtransition.md)
- [MenuWithTransitionAndPopper](playground-vue-menuwithtransitionandpopper.md)
- [MultipleElements](playground-vue-playgrounds-vue-src-components-menu-multiple-elements-multipleelements.md)

## Similarity

```mermaid
quadrantChart
    title Menu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Menu: [0.93, 0.50] radius: 8, color: #1a7f37
    A · docs: [0.03, 0.23]
    A · naive-ui: [0.03, 0.38]
    A11yAccordion: [0.03, 0.16]
    A11yAlertDialog: [0.03, 0.16]
    A11yAvatar: [0.03, 0.12]
    A11yBadge: [0.03, 0.16]
    A11yBreadcrumb: [0.03, 0.16]
    A11yButton: [0.03, 0.16]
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
