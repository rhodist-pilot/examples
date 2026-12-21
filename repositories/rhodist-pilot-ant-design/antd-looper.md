---
name: Looper
repository: rhodist-pilot/ant-design
source: components/spin/Indicator/Looper.tsx
framework: React
written or installed: written
owner: none
score: 60.22
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Looper

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Looper
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Looper"]{1.0000, 0.6667, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.0000, 0.1667, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, percent, className, style. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 27.7 KB of code from outside its repository, most of it from @rc-component/util, is-mobile, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Progress"] --> c["Looper"]
  c --> u0["Indicator"]
```

**Components built on Looper**

- [Indicator](antd-indicator.md)

## Similarity

```mermaid
quadrantChart
    title Looper
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Looper: [0.93, 0.50] radius: 8, color: #1a7f37
    Indicator: [0.73, 0.51]
    Progress: [0.70, 0.62]
    ProgressIcon: [0.58, 0.82]
    InternalTable: [0.53, 0.68]
    Spin: [0.53, 0.92]
    Table: [0.53, 0.69]
    Mentions: [0.52, 0.77]
    List: [0.42, 0.83]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Indicator](antd-indicator.md) | antd | React | 61.0 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Not found in either: what it is for. |
| [Progress](antd-components-spin-indicator-progress-progress.md) | antd | React | 67.3 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Not found in this one: what it is for. |
| [ProgressIcon](antd-progressicon.md) | antd | React | 79.2 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only this one can appear only sometimes, and has a progress bar in text. Only ProgressIcon has a progress bar and room for content. Not found in this one: what it is for. |
| [InternalTable](antd-internaltable.md) | antd | React | 70.7 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only InternalTable can show that it is busy, announce changes and show content. Not found in either: what it is for. |
| [Spin](antd-spin.md) | antd | React | 85.6 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only Spin can show that it is busy, announce changes and show content. Not found in either: what it is for. |
| [Table](antd-table.md) | antd | React | 71.7 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only Table can show that it is busy, announce changes and show content. Not found in either: what it is for. |
| [Mentions](antd-mentions.md) | antd | React | 76.4 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only Mentions can show that it is busy and announce changes, and has room for content. Not found in either: what it is for. |
| [List](antd-list.md) | antd | React | 80.3 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only List can show that it is busy and announce changes, and has an image that can show an image or media. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
