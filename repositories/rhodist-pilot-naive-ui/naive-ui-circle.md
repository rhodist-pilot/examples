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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, status, strokeWidth, fillColor, railColor, railStyle, percentage, offsetDegree, showIndicator, indicatorTextColor, unit, viewBoxWidth, gapDegree, gapOffsetDegree. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 33.1 KB of code from outside its repository, most of it from css-render, lodash-es, @css-render/plugin-bem. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 15934 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'status', 'gapDegree', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: status, fillColor, railStyle, gapDegree. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
