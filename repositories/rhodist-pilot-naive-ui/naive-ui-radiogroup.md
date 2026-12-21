---
name: RadioGroup
repository: rhodist-pilot/naive-ui
source: src/radio/src/RadioGroup.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 64.62
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# RadioGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["RadioGroup"]{1.0000, 0.6750, 0.2143, 0.0000, 0.5000, 0.9625, 1.0000, 0.7000, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: name, options, labelField, valueField, value, defaultValue, size, disabled, onUpdate:value, onUpdateValue. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 101.7 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 43454 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: options, value, defaultValue, size, disabled, onUpdate:value, onUpdateValue. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["RadioGroup"] --> u0["FilterMenu"]
```

**Components built on RadioGroup**

- [FilterMenu](naive-ui-filtermenu.md)

## Similarity

```mermaid
quadrantChart
    title RadioGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    TabGroup: [0.24, 0.76]
    FocusSentinel: [0.23, 0.50]
    FocusTrap: [0.23, 0.77]
    PopoverButton · headlessui/react: [0.23, 0.71]
    PopoverButton · headlessui/vue: [0.23, 0.75]
    PopoverPanel · headlessui/vue: [0.19, 0.75]
    Dialog: [0.18, 0.68]
    PopoverPanel · headlessui/react: [0.18, 0.72]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabGroup](../rhodist-pilot-headlessui/headlessui-react-tabgroup.md) | @headlessui/react | React | 80.0 | Both can react to focus and show content. | Only TabGroup can appear only sometimes. Not found in this one: what it is for. |
| [FocusSentinel](../rhodist-pilot-headlessui/headlessui-react-focussentinel.md) | @headlessui/react | React | 64.3 | Both can react to focus. | Only this one can show content. Only FocusSentinel can appear only sometimes. Not found in this one: what it is for. |
| [FocusTrap](../rhodist-pilot-headlessui/headlessui-react-focustrap.md) | @headlessui/react | React | 80.6 | Both can react to focus. | Only this one can show content. Only FocusTrap can appear only sometimes. Not found in either: what it is for. |
| [PopoverButton · @headlessui/react](../rhodist-pilot-headlessui/headlessui-react-popoverbutton.md) | @headlessui/react | React | 77.0 | Both can react to focus. | Only this one can show content. Only PopoverButton · @headlessui/react can appear only sometimes. Not found in this one: what it is for. |
| [PopoverButton · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-popoverbutton.md) | @headlessui/vue | Vue | 79.9 | Both can react to focus and show content. | Only PopoverButton · @headlessui/vue can be hidden and appear only sometimes. Not found in this one: what it is for. Not found in PopoverButton · @headlessui/vue: what it is made of. |
| [PopoverPanel · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-popoverpanel.md) | @headlessui/vue | Vue | 79.9 | Both can react to focus and show content. | Only PopoverPanel · @headlessui/vue can be hidden and appear only sometimes. Not found in this one: what it is for. |
| [Dialog](../rhodist-pilot-headlessui/headlessui-react-dialog.md) | @headlessui/react | React | 75.7 | Both can react to focus and show content. | Only Dialog can appear elsewhere on the page and appear only sometimes. Not found in either: what it is for. |
| [PopoverPanel · @headlessui/react](../rhodist-pilot-headlessui/headlessui-react-popoverpanel.md) | @headlessui/react | React | 78.1 | Both can react to focus and show content. | Only PopoverPanel · @headlessui/react can appear elsewhere on the page and appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
