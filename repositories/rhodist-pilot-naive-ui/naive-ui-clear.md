---
name: Clear
repository: rhodist-pilot/naive-ui
source: src/_internal/clear/src/Clear.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 69.26
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Clear

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Clear
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Clear"]{1.0000, 0.8889, 0.0714, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: clsPrefix, show, onClear. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 33.3 KB of code from outside its repository, mostly from css-render, lodash-es, @css-render/plugin-bem. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: onClear. Add a type to each one. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ClearIcon"] --> c["Clear"]
  p1["NBaseIcon"] --> c
  p2["NIconSwitchTransition"] --> c
  c --> u0["Input"]
  c --> u1["Suffix"]
```

**Components built on Clear**

- [Input](naive-ui-input.md)
- [Suffix](naive-ui-suffix.md)

## Similarity

```mermaid
quadrantChart
    title Clear
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Clear: [0.93, 0.50] radius: 8, color: #1a7f37
    Empty: [0.62, 0.46]
    Result: [0.62, 0.47]
    Circle: [0.59, 0.52]
    Line: [0.58, 0.50]
    Close: [0.56, 0.57]
    Icon: [0.56, 0.45]
    BackTop: [0.54, 0.46]
    SortButton: [0.52, 0.35]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Empty](naive-ui-src-empty-src-empty-empty.md) | naive-ui | Vue | 66.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Not found in either: what it is for. |
| [Result](naive-ui-result.md) | naive-ui | Vue | 67.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Not found in either: what it is for. |
| [Circle](naive-ui-circle.md) | naive-ui | Vue | 70.2 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only Circle has an icon that can draw a picture. Not found in either: what it is for. |
| [Line](naive-ui-line.md) | naive-ui | Vue | 69.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has text. Not found in either: what it is for. |
| [Close](naive-ui-close.md) | naive-ui | Vue | 73.5 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can appear only sometimes, and has room for content. Not found in either: what it is for. |
| [Icon](naive-ui-icon.md) | naive-ui | Vue | 66.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can appear only sometimes, and has room for content. Not found in either: what it is for. |
| [BackTop](naive-ui-backtop.md) | naive-ui | Vue | 67.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only BackTop can appear elsewhere on the page. Not found in this one: what it is for. Not found in BackTop: what it is for and what it is made of. |
| [SortButton](naive-ui-sortbutton.md) | naive-ui | Vue | 60.1 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has room for content. Only SortButton has an icon that can draw a picture, and has an icon in text. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
