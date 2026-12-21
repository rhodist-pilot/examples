---
name: FocusSentinel
repository: rhodist-pilot/headlessui
source: packages/@headlessui-react/src/internal/focus-sentinel.tsx
framework: React
written or installed: written
owner: none
score: 64.35
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - labels from page
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - PopoverButton
  - TabGroup
component version: 2.2.10
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FocusSentinel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FocusSentinel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["FocusSentinel"]{0.7500, 1.0000, 0.7500, 0.0714, 0.0000, 0.8572, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onFocus. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Hidden"] --> c["FocusSentinel"]
  c --> u0["TabGroup"]
```

**Components built on FocusSentinel**

- [TabGroup](headlessui-react-tabgroup.md)

## Similarity

```mermaid
quadrantChart
    title FocusSentinel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FocusSentinel: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverButton · headlessui/react: [0.81, 0.71]
    TabGroup: [0.80, 0.76]
    PopoverButton · headlessui/vue: [0.70, 0.76]
    FocusTrap: [0.65, 0.77]
    PopoverPanel · headlessui/vue: [0.58, 0.76]
    Button: [0.54, 0.20]
    PopoverPanel · headlessui/react: [0.52, 0.73]
    Dialog: [0.49, 0.69]
```

The most similar is PopoverButton · @headlessui/react. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PopoverButton · @headlessui/react](headlessui-react-popoverbutton.md) | @headlessui/react | React | 77.0 | Both are buttons. Both can appear only sometimes, and have a button that can react to focus. | — |
| [TabGroup](headlessui-react-tabgroup.md) | @headlessui/react | React | 80.0 | Both are buttons. Both can appear only sometimes, and have a button that can react to focus. | Only TabGroup can show content. |
| [PopoverButton · @headlessui/vue](headlessui-vue-popoverbutton.md) | @headlessui/vue | Vue | 79.9 | Both are buttons. Both can appear only sometimes, and have a button that can react to focus. | Only PopoverButton · @headlessui/vue can be hidden and show content. Not found in PopoverButton · @headlessui/vue: what it is made of. |
| [FocusTrap](headlessui-react-focustrap.md) | @headlessui/react | React | 80.6 | Both can appear only sometimes, and have a button that can react to focus. | Not found in FocusTrap: what it is for. |
| [PopoverPanel · @headlessui/vue](headlessui-vue-popoverpanel.md) | @headlessui/vue | Vue | 79.9 | Both are buttons. Both can appear only sometimes, and have a button that can react to focus. | Only this one has a button. Only PopoverPanel · @headlessui/vue can be hidden and show content, and has room for content. |
| [Button](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-roving-focus-client-button.md) | @repo/ssr-testing | React | 46.4 | Both are buttons. Both have a button that can react to focus. | Only this one can appear only sometimes. Only Button has a button that can show content and be pressed. |
| [PopoverPanel · @headlessui/react](headlessui-react-popoverpanel.md) | @headlessui/react | React | 78.1 | Both can appear only sometimes, and have a button that can react to focus. | Only PopoverPanel · @headlessui/react can appear elsewhere on the page and show content. Not found in PopoverPanel · @headlessui/react: what it is for. |
| [Dialog](headlessui-react-dialog.md) | @headlessui/react | React | 75.7 | Both can appear only sometimes, and have a button that can react to focus. | Only Dialog can appear elsewhere on the page and show content, and has room for content. Not found in Dialog: what it is for. |
