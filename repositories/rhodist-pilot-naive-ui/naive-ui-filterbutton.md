---
name: FilterButton
repository: rhodist-pilot/naive-ui
source: src/data-table/src/HeaderButton/FilterButton.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 65.33
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - required input defaults
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# FilterButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FilterButton
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["FilterButton"]{1.0000, 0.6000, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.6667, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: column, options. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 204.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 28.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 247.3 KB of code from outside its repository, mostly from lodash-es, vueuc, @juggle/resize-observer. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: column, options. Add a type to each one. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: column. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["FilterIcon"] --> c["FilterButton"]
  p1["NBaseIcon"] --> c
  p2["NDataTableFilterMenu"] --> c
  p3["NPopover"] --> c
  p4["RenderFilter"] --> c
```

## Similarity

```mermaid
quadrantChart
    title FilterButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FilterButton: [0.93, 0.50] radius: 8, color: #1a7f37
    FilterMenu: [0.58, 0.48]
    CascaderMenu: [0.40, 0.49]
    Tree: [0.39, 0.38]
    Modal: [0.37, 0.48]
    NModalEnvironment: [0.37, 0.45]
    NModalProvider: [0.37, 0.37]
    NDialogEnvironment: [0.37, 0.41]
    NDialogProvider: [0.37, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FilterMenu](naive-ui-filtermenu.md) | naive-ui | Vue | 64.0 | Both have a radio button that can hold a value, react to focus and work in a form, and have a checkbox that can carry a label. | Only this one has text that can be disabled, carry a label and be hidden. Not found in either: what it is for. |
| [CascaderMenu](naive-ui-cascadermenu.md) | naive-ui | Vue | 64.9 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has a radio button that can hold a value, work in a form and be disabled. Not found in either: what it is for. |
| [Tree](naive-ui-tree.md) | naive-ui | Vue | 58.1 | Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has a radio button that can hold a value, be disabled and change a value. Only Tree has text that can take drag and drop. Not found in either: what it is for. |
| [Modal](naive-ui-modal.md) | naive-ui | Vue | 64.4 | Both can scroll, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has a radio button that can hold a value and be disabled, and has a checkbox that can carry a label. Not found in either: what it is for. |
| [NModalEnvironment](naive-ui-nmodalenvironment.md) | naive-ui | Vue | 62.2 | Both can scroll, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has a radio button that can hold a value and be disabled, and has a checkbox that can carry a label. Not found in either: what it is for. |
| [NModalProvider](naive-ui-nmodalprovider.md) | naive-ui | Vue | 57.2 | Both can scroll, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has a radio button that can hold a value and be disabled, and has a checkbox that can carry a label. Not found in either: what it is for. |
| [NDialogEnvironment](naive-ui-ndialogenvironment.md) | naive-ui | Vue | 59.6 | Both can scroll, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has a radio button that can hold a value and be disabled, and has a checkbox that can carry a label. Not found in this one: what it is for. |
| [NDialogProvider](naive-ui-ndialogprovider.md) | naive-ui | Vue | 63.9 | Both can scroll, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has a radio button that can hold a value and be disabled, and has a checkbox that can carry a label. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
