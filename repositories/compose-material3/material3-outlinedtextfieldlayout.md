---
name: OutlinedTextFieldLayout
repository: compose/material3
source: commonMain/androidx/compose/material3/OutlinedTextField.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 78.22
findings:
  - controlled uncontrolled support
  - few inputs
  - few runtime dependencies
  - input documentation
  - input naming
  - simple functions
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# OutlinedTextFieldLayout

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title OutlinedTextFieldLayout
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["OutlinedTextFieldLayout"]{1.0000, 0.6833, 0.4286, 0.4286, 0.6708, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, textField, placeholder, label, leading, trailing, prefix, suffix, singleLine, labelPosition, labelProgress, onLabelMeasured, container, supporting, paddingValues. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **File size.** The component is 1082 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 23. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: textField (slot), placeholder (slot), label (slot), leading (slot), trailing (slot), prefix (slot), suffix (slot), container (slot), supporting (slot). _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 15 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["OutlinedTextFieldLayout"] --> u0["CommonDecorationBox"]
```

**Components built on OutlinedTextFieldLayout**

- [CommonDecorationBox](material3-commondecorationbox.md)

## Similarity

```mermaid
quadrantChart
    title OutlinedTextFieldLayout
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    OutlinedTextFieldLayout: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion: [0.36, 0.23]
    AccordionContent: [0.36, 0.33]
    AccordionItem: [0.36, 0.34]
    AlertDialogContent: [0.36, 0.26]
    AlertDialogOverlay: [0.36, 0.42]
    AnchorAdapter: [0.36, 0.40]
    AnimatedNavigationItem: [0.36, 0.45]
    AnimatedNavigationItemLayout: [0.36, 0.29]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accordion](../rhodist-pilot-bits-ui/bits-ui-accordion.md) | bits-ui | Svelte | 62.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AccordionContent](../rhodist-pilot-bits-ui/bits-ui-accordioncontent.md) | bits-ui | Svelte | 67.8 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AccordionItem](../rhodist-pilot-bits-ui/bits-ui-accordionitem.md) | bits-ui | Svelte | 68.7 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogContent](../rhodist-pilot-bits-ui/bits-ui-alertdialogcontent.md) | bits-ui | Svelte | 63.6 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogOverlay](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogoverlay.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnchorAdapter](../rhodist-pilot-naive-ui/naive-ui-anchoradapter.md) | naive-ui | Vue | 72.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedNavigationItem](material3-animatednavigationitem.md) | material3 | Jetpack Compose | 75.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedNavigationItemLayout](material3-animatednavigationitemlayout.md) | material3 | Jetpack Compose | 65.4 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
