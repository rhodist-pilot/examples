---
name: CommonDecorationBox
repository: compose/material3
source: commonMain/androidx/compose/material3/internal/TextFieldImpl.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 69.75
findings:
  - component description
  - element access
  - few inputs
  - few runtime dependencies
  - few todos
  - input documentation
  - input naming
  - simple functions
  - small files
  - style overrides
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# CommonDecorationBox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CommonDecorationBox
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["CommonDecorationBox"]{1.0000, 0.5333, 0.0000, 0.4286, 0.7600, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: type, visualText, innerTextField, labelPosition, label, placeholder, leadingIcon, trailingIcon, prefix, suffix, supportingText, singleLine, enabled, isError, interactionSource, contentPadding, colors, container. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: innerTextField (slot), label (slot), placeholder (slot), leadingIcon (slot), trailingIcon (slot), prefix (slot), suffix (slot), supportingText (slot), container (slot). _Effort: large._
- **Input count.** The component takes 18 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 23. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 2 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 459 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["OutlinedTextFieldLayout"] --> c["CommonDecorationBox"]
  p1["TextFieldLayout"] --> c
  p2["TextFieldTransitionScope"] --> c
  c --> u0["DecorationBox"]
```

**Components built on CommonDecorationBox**

- [DecorationBox](material3-decorationbox.md)

## Similarity

```mermaid
quadrantChart
    title CommonDecorationBox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CommonDecorationBox: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion: [0.36, 0.37]
    AccordionContent: [0.36, 0.47]
    AccordionItem: [0.36, 0.48]
    AlertDialogContent: [0.36, 0.40]
    AlertDialogOverlay: [0.36, 0.56]
    AnchorAdapter: [0.36, 0.54]
    AnimatedNavigationItem: [0.36, 0.59]
    AnimatedNavigationItemLayout: [0.36, 0.43]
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

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
