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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onFocus. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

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
    Button: [0.54, 0.22]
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
| [Button](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-roving-focus-client-button.md) | @repo/ssr-testing | React | 47.7 | Both are buttons. Both have a button that can react to focus. | Only this one can appear only sometimes. Only Button has a button that can show content and be pressed. |
| [PopoverPanel · @headlessui/react](headlessui-react-popoverpanel.md) | @headlessui/react | React | 78.1 | Both can appear only sometimes, and have a button that can react to focus. | Only PopoverPanel · @headlessui/react can appear elsewhere on the page and show content. Not found in PopoverPanel · @headlessui/react: what it is for. |
| [Dialog](headlessui-react-dialog.md) | @headlessui/react | React | 75.7 | Both can appear only sometimes, and have a button that can react to focus. | Only Dialog can appear elsewhere on the page and show content, and has room for content. Not found in Dialog: what it is for. |
