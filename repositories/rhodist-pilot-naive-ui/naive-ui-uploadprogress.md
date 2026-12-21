---
name: UploadProgress
repository: rhodist-pilot/naive-ui
source: src/upload/src/UploadProgress.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 68.55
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

# UploadProgress

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title UploadProgress
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["UploadProgress"]{1.0000, 0.8667, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.6667, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: show, percentage, status. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 55113 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 109.0 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 9477 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required input 'status', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: status. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NFadeInExpandTransition"] --> c["UploadProgress"]
  p1["NProgress"] --> c
  c --> u0["UploadFile"]
```

**Components built on UploadProgress**

- [UploadFile](naive-ui-uploadfile.md)

## Similarity

```mermaid
quadrantChart
    title UploadProgress
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    UploadProgress: [0.93, 0.50] radius: 8, color: #1a7f37
    Progress: [0.46, 0.46]
    Alert: [0.42, 0.50]
    Empty: [0.40, 0.47]
    Result: [0.40, 0.48]
    Circle: [0.40, 0.53]
    Close: [0.39, 0.58]
    Icon: [0.39, 0.46]
    CollapseItem: [0.38, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Progress](naive-ui-progress.md) | naive-ui | Vue | 66.0 | Both can keep a value within limits, and have text that can be disabled, carry a label and be pressed. | Only this one can work in a form. Not found in either: what it is for. |
| [Alert](naive-ui-alert.md) | naive-ui | Vue | 68.5 | Both can work in a form, and have text that can be disabled, carry a label and be pressed. | Only this one can keep a value within limits and hold a value, and has an icon that can draw a picture. Not found in either: what it is for. |
| [Empty](naive-ui-src-empty-src-empty-empty.md) | naive-ui | Vue | 66.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can keep a value within limits, work in a form and hold a value. Not found in either: what it is for. |
| [Result](naive-ui-result.md) | naive-ui | Vue | 67.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can keep a value within limits, work in a form and hold a value. Not found in either: what it is for. |
| [Circle](naive-ui-circle.md) | naive-ui | Vue | 70.2 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can keep a value within limits, work in a form and hold a value. Not found in either: what it is for. |
| [Close](naive-ui-close.md) | naive-ui | Vue | 73.5 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can keep a value within limits, work in a form and hold a value. Not found in either: what it is for. |
| [Icon](naive-ui-icon.md) | naive-ui | Vue | 66.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can keep a value within limits, work in a form and hold a value. Not found in either: what it is for. |
| [CollapseItem](naive-ui-collapseitem.md) | naive-ui | Vue | 65.4 | Both can work in a form, and have text that can be disabled, carry a label and be pressed. | Only this one can keep a value within limits and hold a value. Only CollapseItem has an icon in text. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
