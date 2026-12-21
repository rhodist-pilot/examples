---
name: Spin
repository: rhodist-pilot/ant-design
source: components/spin/index.tsx
framework: React
written or installed: written
owner: none
score: 85.56
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Spin

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Spin
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Spin"]{1.0000, 1.0000, 0.7092, 0.7344, 0.8400, 0.5000, 0.8875, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 10 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 54912 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 180.7 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 8999 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: tip (slot), description (slot). _Effort: large._
- **Input count.** The component takes 16 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, rootClassName, style, tip, description, wrapperClassName, children, percent, classNames, styles. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 19. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Indicator"] --> c["Spin"]
  c --> u0["InternalTable"]
  c --> u1["List"]
  c --> u2["Mentions"]
```

**Components built on Spin**

- [InternalTable](antd-internaltable.md)
- [List](antd-list.md)
- [Mentions](antd-mentions.md)

## Similarity

```mermaid
quadrantChart
    title Spin
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Spin: [0.93, 0.50] radius: 8, color: #1a7f37
    InternalTable: [0.63, 0.25]
    Mentions: [0.63, 0.35]
    Table: [0.63, 0.27]
    Indicator: [0.53, 0.09]
    Looper: [0.53, 0.08]
    List: [0.52, 0.41]
    Progress: [0.51, 0.20]
    ProgressIcon: [0.42, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [InternalTable](antd-internaltable.md) | antd | React | 70.7 | Both can show that it is busy, and have a progress bar that can draw a picture, keep a value within limits and hold a value. | Not found in either: what it is for. |
| [Mentions](antd-mentions.md) | antd | React | 76.4 | Both can show that it is busy, and have a progress bar that can draw a picture, keep a value within limits and hold a value. | Not found in either: what it is for. |
| [Table](antd-table.md) | antd | React | 71.7 | Both can show that it is busy, and have a progress bar that can draw a picture, keep a value within limits and hold a value. | Not found in either: what it is for. |
| [Indicator](antd-indicator.md) | antd | React | 61.0 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only this one can show that it is busy, announce changes and show content. Not found in either: what it is for. |
| [Looper](antd-looper.md) | antd | React | 60.2 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only this one can show that it is busy, announce changes and show content. Not found in either: what it is for. |
| [List](antd-list.md) | antd | React | 80.3 | Both can show that it is busy, and have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only List has an image that can show an image or media and carry a label. Not found in either: what it is for. |
| [Progress](antd-components-spin-indicator-progress-progress.md) | antd | React | 67.3 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only this one can show that it is busy and announce changes. Not found in this one: what it is for. |
| [ProgressIcon](antd-progressicon.md) | antd | React | 79.2 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only this one can show that it is busy and announce changes, and has a progress bar in text. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
