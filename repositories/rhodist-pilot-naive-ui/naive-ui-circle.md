---
name: Circle
repository: rhodist-pilot/naive-ui
source: src/progress/src/Circle.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 70.22
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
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

# Circle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Circle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Circle"]{1.0000, 1.0000, 0.7557, 0.2143, 0.0000, 0.5000, 0.9500, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: clsPrefix, status, strokeWidth, fillColor, railColor, railStyle, percentage, offsetDegree, showIndicator, indicatorTextColor, unit, viewBoxWidth, gapDegree, gapOffsetDegree. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 33.1 KB of code from outside its repository, mostly from css-render, lodash-es, @css-render/plugin-bem. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 15.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: status, gapDegree. Show a fallback when one is missing, or declare its type. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: status, fillColor, railStyle, gapDegree. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NBaseIcon"] --> c["Circle"]
  c --> u0["Progress"]
```

**Components built on Circle**

- [Progress](naive-ui-progress.md)

## Similarity

```mermaid
quadrantChart
    title Circle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Circle: [0.93, 0.50] radius: 8, color: #1a7f37
    Empty: [0.64, 0.45]
    Result: [0.64, 0.46]
    Close: [0.61, 0.55]
    Clear: [0.59, 0.48]
    Icon: [0.59, 0.43]
    Line: [0.59, 0.48]
    SortButton: [0.58, 0.33]
    Alert: [0.56, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Empty](naive-ui-src-empty-src-empty-empty.md) | naive-ui | Vue | 66.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture. Only Empty has room for content in text. Not found in either: what it is for. |
| [Result](naive-ui-result.md) | naive-ui | Vue | 67.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture. Only Result has room for content in text. Not found in either: what it is for. |
| [Close](naive-ui-close.md) | naive-ui | Vue | 73.5 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can appear only sometimes, has an icon that can draw a picture, and has room for content. Not found in either: what it is for. |
| [Clear](naive-ui-clear.md) | naive-ui | Vue | 69.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture. Not found in either: what it is for. |
| [Icon](naive-ui-icon.md) | naive-ui | Vue | 66.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can appear only sometimes, has an icon that can draw a picture, and has room for content. Only Icon has room for content in text. Not found in either: what it is for. |
| [Line](naive-ui-line.md) | naive-ui | Vue | 69.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture, and has text. Not found in either: what it is for. |
| [SortButton](naive-ui-sortbutton.md) | naive-ui | Vue | 60.1 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has room for content. Only SortButton has an icon in text. Not found in this one: what it is for. |
| [Alert](naive-ui-alert.md) | naive-ui | Vue | 68.5 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture. Only Alert can work in a form. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
