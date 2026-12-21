---
name: Calendar
repository: rhodist-pilot/naive-ui
source: src/calendar/src/Calendar.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 65.14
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
  - small files
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Calendar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Calendar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Calendar"]{1.0000, 0.6429, 0.2143, 0.0000, 0.5000, 0.9720, 1.0000, 0.8333, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: isDateDisabled, value, defaultValue, onPanelChange, onUpdate:value, onUpdateValue. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 98202 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 219.1 KB of code from outside its repository, most of it from date-fns, lodash-es, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 15323 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: isDateDisabled, defaultValue, onPanelChange, onUpdate:value, onUpdateValue. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **File size.** The component is 356 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `Calendar.tsx:21`: Identifier 'Fragment' is imported but never used.

### Impact

```mermaid
flowchart LR
  p0["ChevronLeftIcon"] --> c["Calendar"]
  p1["ChevronRightIcon"] --> c
  p2["NBaseIcon"] --> c
  p3["NButton"] --> c
  p4["NButtonGroup"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Calendar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Calendar: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsButton: [0.58, 0.52]
    PopconfirmPanel: [0.58, 0.44]
    NDialog: [0.58, 0.58]
    Popconfirm: [0.56, 0.46]
    Tabs: [0.51, 0.37]
    BodyWrapper: [0.50, 0.54]
    Modal: [0.48, 0.49]
    NModalEnvironment: [0.48, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsButton](naive-ui-tabsbutton.md) | naive-ui | Vue | 66.4 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has a button in a group, a group and room for content. Not found in this one: what it is for. |
| [PopconfirmPanel](naive-ui-popconfirmpanel.md) | naive-ui | Vue | 61.4 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has a button in a group, a group and an icon in text. Not found in either: what it is for. |
| [NDialog](naive-ui-ndialog.md) | naive-ui | Vue | 70.2 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has a button in a group, a group and an icon in text. Not found in this one: what it is for. |
| [Popconfirm](naive-ui-popconfirm.md) | naive-ui | Vue | 62.8 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has a button in a group, a group and an icon in text. Only Popconfirm can appear elsewhere on the page. Not found in either: what it is for. |
| [Tabs](naive-ui-tabs.md) | naive-ui | Vue | 57.1 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has a button in a group. Only Tabs can scroll and react to hover. Not found in either: what it is for. |
| [BodyWrapper](naive-ui-bodywrapper.md) | naive-ui | Vue | 67.5 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only BodyWrapper can scroll and react to hover. Not found in either: what it is for. |
| [Modal](naive-ui-modal.md) | naive-ui | Vue | 64.4 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only Modal can scroll, react to hover and appear elsewhere on the page. Not found in either: what it is for. |
| [NModalEnvironment](naive-ui-nmodalenvironment.md) | naive-ui | Vue | 62.2 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only NModalEnvironment can scroll, react to hover and appear elsewhere on the page. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
