---
name: Indicator
repository: rhodist-pilot/ant-design
source: components/spin/Indicator/index.tsx
framework: React
written or installed: written
owner: none
score: 61.02
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Indicator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Indicator
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Indicator"]{1.0000, 0.5000, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, indicator, percent, className, style. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: indicator (slot). Rename them to match. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 27.7 KB of code from outside its repository, mostly from @rc-component/util, is-mobile, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Looper"] --> c["Indicator"]
  c --> u0["Spin"]
```

**Components built on Indicator**

- [Spin](antd-spin.md)

## Similarity

```mermaid
quadrantChart
    title Indicator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Indicator: [0.93, 0.50] radius: 8, color: #1a7f37
    Looper: [0.73, 0.49]
    Progress: [0.70, 0.61]
    ProgressIcon: [0.58, 0.80]
    InternalTable: [0.53, 0.66]
    Spin: [0.53, 0.91]
    Table: [0.53, 0.68]
    Mentions: [0.52, 0.76]
    List: [0.42, 0.82]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Looper](antd-looper.md) | antd | React | 60.2 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Not found in either: what it is for. |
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
