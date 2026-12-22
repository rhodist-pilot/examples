---
name: IconSwitchTransition
repository: rhodist-pilot/naive-ui
source: src/_internal/icon-switch-transition/src/IconSwitchTransition.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 63.46
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# IconSwitchTransition

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title IconSwitchTransition
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["IconSwitchTransition"]{1.0000, 0.5000, 0.1000, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 0.2 KB of code from outside its repository, most of it from vooks. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["IconSwitchTransition"] --> u0["Checkbox"]
  c --> u1["Clear"]
  c --> u2["ExpandTrigger"]
  c --> u3["Loading"]
  c --> u4["Message"]
  c --> u5["NButton"]
  c --> u6["Step"]
  c --> u7["Switch"]
  c --> u8["TreeNodeSwitcher"]
  c --> u9["UploadFile"]
  c --> u10["1 more"]
```

**Components built on IconSwitchTransition**

- [Checkbox](naive-ui-checkbox.md)
- [Clear](naive-ui-clear.md)
- [ExpandTrigger](naive-ui-expandtrigger.md)
- [Loading](naive-ui-loading.md)
- [Message](naive-ui-message.md)
- [NButton](naive-ui-nbutton.md)
- [Step](naive-ui-step.md)
- [Switch](naive-ui-switch.md)
- [TreeNodeSwitcher](naive-ui-treenodeswitcher.md)
- [UploadFile](naive-ui-uploadfile.md)

<details>
<summary>1 more</summary>

- [XButton](naive-ui-xbutton.md)

</details>

## Similarity

```mermaid
quadrantChart
    title IconSwitchTransition
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    IconSwitchTransition: [0.93, 0.50] radius: 8, color: #1a7f37
    A · docs: [0.03, 0.50]
    A · naive-ui: [0.03, 0.65]
    A11yAccordion: [0.03, 0.44]
    A11yAlertDialog: [0.03, 0.44]
    A11yAvatar: [0.03, 0.39]
    A11yBadge: [0.03, 0.44]
    A11yBreadcrumb: [0.03, 0.44]
    A11yButton: [0.03, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A · docs](../rhodist-pilot-bits-ui/docs-a.md) | docs | Svelte | 63.6 | — | Only A · docs has a link that can open somewhere else, show content and go somewhere. Not found in this one: what it is for and what it is made of. |
| [A · naive-ui](naive-ui-a.md) | naive-ui | Vue | 72.4 | — | Only A · naive-ui can show content. Not found in this one: what it is for and what it is made of. Not found in A · naive-ui: what it is for. |
| [A11yAccordion](../rhodist-pilot-spark-web/spark-a11yaccordion.md) | spark | React | 59.7 | — | Only A11yAccordion has a region that can carry a label, and has a button that can control another part and open and close. Not found in this one: what it is for and what it is made of. |
| [A11yAlertDialog](../rhodist-pilot-spark-web/spark-a11yalertdialog.md) | spark | React | 59.7 | — | Only A11yAlertDialog has an alert dialog that can show content, has text that can control another part, and has a region that can show content. Not found in this one: what it is for and what it is made of. |
| [A11yAvatar](../rhodist-pilot-spark-web/spark-a11yavatar.md) | spark | React | 56.8 | — | Only A11yAvatar has a status that can carry a label and show content, and has an image that can be hidden. Not found in this one: what it is for and what it is made of. |
| [A11yBadge](../rhodist-pilot-spark-web/spark-a11ybadge.md) | spark | React | 59.7 | — | Only A11yBadge has a status that can carry a label and show content, and has a button that can announce changes. Not found in this one: what it is for and what it is made of. |
| [A11yBreadcrumb](../rhodist-pilot-spark-web/spark-a11ybreadcrumb.md) | spark | React | 59.7 | — | Only A11yBreadcrumb has a link that can mark the current item, has a navigation that can carry a label, and has a list that can show content. Not found in this one: what it is for and what it is made of. |
| [A11yButton](../rhodist-pilot-spark-web/spark-a11ybutton.md) | spark | React | 59.7 | — | Only A11yButton has a button that can announce changes, show that it is busy and be disabled. Not found in this one: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
