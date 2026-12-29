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
rhodist version: source-104857db1256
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

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, percent, className, style. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 27.7 KB of code from outside its repository, mostly from @rc-component/util, is-mobile, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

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
