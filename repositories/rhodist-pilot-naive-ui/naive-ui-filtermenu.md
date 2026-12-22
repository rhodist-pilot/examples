---
name: FilterMenu
repository: rhodist-pilot/naive-ui
source: src/data-table/src/HeaderButton/FilterMenu.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 64.02
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - required input defaults
  - simple functions
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# FilterMenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FilterMenu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["FilterMenu"]{1.0000, 0.6429, 0.2143, 0.0000, 0.5000, 0.9625, 1.0000, 0.6667, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: column, radioGroupName, multiple, value, options, onConfirm, onClear, onChange. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 156108 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 141.9 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 21746 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: column, value, options, onConfirm, onClear, onChange. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'column', 'options', 'onConfirm', 'onClear', 'onChange', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NButton"] --> c["FilterMenu"]
  p1["NCheckbox"] --> c
  p2["NCheckboxGroup"] --> c
  p3["NRadio"] --> c
  p4["NRadioGroup"] --> c
  p5["NScrollbar"] --> c
  c --> u0["FilterButton"]
```

**Components built on FilterMenu**

- [FilterButton](naive-ui-filterbutton.md)

## Similarity

```mermaid
quadrantChart
    title FilterMenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FilterMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    FilterButton: [0.58, 0.52]
    CascaderMenu: [0.35, 0.51]
    Tree: [0.35, 0.40]
    Month: [0.32, 0.55]
    MotionWrapper: [0.32, 0.54]
    PanelHeader: [0.32, 0.55]
    CascaderSubmenu: [0.31, 0.49]
    Panel: [0.31, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FilterButton](naive-ui-filterbutton.md) | naive-ui | Vue | 65.3 | Both have a radio button that can hold a value, react to focus and work in a form, and have a checkbox that can carry a label. | Only FilterButton has text that can be disabled, carry a label and be hidden. Not found in either: what it is for. |
| [CascaderMenu](naive-ui-cascadermenu.md) | naive-ui | Vue | 64.9 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has a radio button that can hold a value, work in a form and be disabled. Only CascaderMenu has text that can be disabled, carry a label and be hidden. Not found in either: what it is for. |
| [Tree](naive-ui-tree.md) | naive-ui | Vue | 58.1 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has a radio button that can hold a value, be disabled and change a value. Only Tree has text that can take drag and drop, be disabled and carry a label. Not found in either: what it is for. |
| [Month](naive-ui-month.md) | naive-ui | Vue | 67.3 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Only this one has a radio button that can hold a value and be disabled, and has a checkbox that can carry a label. Not found in either: what it is for. |
| [MotionWrapper](naive-ui-motionwrapper.md) | naive-ui | Vue | 66.3 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has a radio button that can hold a value, react to focus and be disabled. Only MotionWrapper has text that can take drag and drop, be disabled and carry a label. Not found in either: what it is for. |
| [PanelHeader](naive-ui-panelheader.md) | naive-ui | Vue | 66.9 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Only this one has a radio button that can hold a value and be disabled, and has a checkbox that can carry a label. Only PanelHeader can appear elsewhere on the page. Not found in either: what it is for. |
| [CascaderSubmenu](naive-ui-cascadersubmenu.md) | naive-ui | Vue | 63.1 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has a radio button that can hold a value, react to focus and work in a form. Only CascaderSubmenu has text that can be disabled, carry a label and be hidden. Not found in either: what it is for. |
| [Panel](naive-ui-panel.md) | naive-ui | Vue | 61.7 | Both can scroll and work in a form, and have a button that can react to focus and respond to keys. | Only this one has a radio button that can hold a value and be disabled, and has a checkbox that can carry a label. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
