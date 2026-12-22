---
name: Split
repository: rhodist-pilot/naive-ui
source: src/split/src/Split.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 61.63
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - ssr compatibility
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Split

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Split
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Split"]{1.0000, 0.5625, 0.2143, 0.0000, 0.5000, 0.8375, 1.0000, 0.7647, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: direction, resizeTriggerSize, disabled, defaultSize, onUpdate:size, onUpdateSize, size, min, max, pane1Class, pane1Style, pane2Class, pane2Style, onDragStart, onDragMove, onDragEnd, watchProps. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 115.2 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: direction, defaultSize, onUpdate:size, onUpdateSize, size, min, max, pane1Style, pane2Style, onDragStart, onDragMove, onDragEnd, watchProps. _Effort: medium._
- **Input count.** The component takes 17 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 23. Extract conditions into named helpers, or decompose the function. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Split
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Split: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogAction: [0.31, 0.57]
    AlertDialogCancel: [0.31, 0.58]
    AppearExample: [0.31, 0.35]
    ComboboxTrigger: [0.31, 0.58]
    NzSider: [0.26, 0.58]
    AccordionHiddenUntilFoundTest: [0.25, 0.76]
    AccordionMultiHiddenUntilFoundTest: [0.25, 0.76]
    AccordionMultiTestControlled: [0.25, 0.76]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogAction](../rhodist-pilot-bits-ui/bits-ui-alertdialogaction.md) | bits-ui | Svelte | 65.6 | Both can be pressed, appear only sometimes and show content, and have room for content. | Not found in this one: what it is for. |
| [AlertDialogCancel](../rhodist-pilot-bits-ui/bits-ui-alertdialogcancel.md) | bits-ui | Svelte | 66.6 | Both can be pressed, appear only sometimes and show content, and have room for content. | Not found in this one: what it is for. |
| [AppearExample](../rhodist-pilot-headlessui/playground-react-appearexample.md) | playground-react | React | 52.7 | Both can be pressed, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [ComboboxTrigger](../rhodist-pilot-bits-ui/bits-ui-comboboxtrigger.md) | bits-ui | Svelte | 66.6 | Both can be pressed, appear only sometimes and show content, and have room for content. | Not found in this one: what it is for. |
| [NzSider](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsider.md) | ng-zorro-antd | Angular | 66.6 | Both can be pressed, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AccordionHiddenUntilFoundTest](../rhodist-pilot-bits-ui/tests-accordionhiddenuntilfoundtest.md) | tests | Svelte | 77.5 | Both can be pressed, appear only sometimes and show content. | Only this one has room for content. Only AccordionHiddenUntilFoundTest has text in a main and a button in a main. Not found in this one: what it is for. |
| [AccordionMultiHiddenUntilFoundTest](../rhodist-pilot-bits-ui/tests-accordionmultihiddenuntilfoundtest.md) | tests | Svelte | 77.5 | Both can be pressed, appear only sometimes and show content. | Only this one has room for content. Only AccordionMultiHiddenUntilFoundTest has text in a main and a button in a main. Not found in this one: what it is for. |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both can be pressed, appear only sometimes and show content. | Only this one has room for content. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
