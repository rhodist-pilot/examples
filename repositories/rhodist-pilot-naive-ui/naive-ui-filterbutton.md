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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: column, options. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 204267 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 28378 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 247.3 KB of code from outside its repository, most of it from lodash-es, vueuc, @juggle/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: column, options. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required input 'column', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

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
