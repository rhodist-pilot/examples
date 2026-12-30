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
rhodist version: source-253f0ffe9790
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: column, radioGroupName, multiple, value, options, onConfirm, onClear, onChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 156.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 141.9 KB of code from outside its repository, mostly from lodash-es, @juggle/resize-observer, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 21.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: column, value, options, onConfirm, onClear, onChange. Add a type to each one. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: column, options, onConfirm, onClear, onChange. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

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
