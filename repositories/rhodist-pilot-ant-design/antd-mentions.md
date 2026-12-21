---
name: Mentions
repository: rhodist-pilot/ant-design
source: components/mentions/index.tsx
framework: React
written or installed: written
owner: none
score: 76.42
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - simple functions
  - visual regression baseline
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Mentions

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Mentions
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Mentions"]{1.0000, 0.7000, 0.7570, 0.4400, 0.5000, 0.9750, 1.0000, 0.8000, 0.0278, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 17 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 153527 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 22745 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 588.4 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @rc-component/menu. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 18 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: rootClassName, loading, status, options, popupClassName, variant, classNames, styles, size, prefixCls, className, disabled, filterOption, children, notFoundContent, allowClear, style, popupRender. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RcMentions"] --> c["Mentions"]
  p1["Spin"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Mentions
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Mentions: [0.93, 0.50] radius: 8, color: #1a7f37
    InternalTable: [0.63, 0.41]
    Spin: [0.63, 0.65]
    Table: [0.63, 0.42]
    Indicator: [0.52, 0.24]
    Looper: [0.52, 0.23]
    List: [0.52, 0.56]
    Progress: [0.49, 0.35]
    ProgressIcon: [0.44, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [InternalTable](antd-internaltable.md) | antd | React | 70.7 | Both can show that it is busy, and have a progress bar that can draw a picture, keep a value within limits and hold a value. | Not found in either: what it is for. |
| [Spin](antd-spin.md) | antd | React | 85.6 | Both can show that it is busy, and have a progress bar that can draw a picture, keep a value within limits and hold a value. | Not found in either: what it is for. |
| [Table](antd-table.md) | antd | React | 71.7 | Both can show that it is busy, and have a progress bar that can draw a picture, keep a value within limits and hold a value. | Not found in either: what it is for. |
| [Indicator](antd-indicator.md) | antd | React | 61.0 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only this one can show that it is busy and announce changes, and has room for content. Not found in either: what it is for. |
| [Looper](antd-looper.md) | antd | React | 60.2 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only this one can show that it is busy and announce changes, and has room for content. Not found in either: what it is for. |
| [List](antd-list.md) | antd | React | 80.3 | Both can show that it is busy, and have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only List has an image that can show an image or media and carry a label. Not found in either: what it is for. |
| [Progress](antd-components-spin-indicator-progress-progress.md) | antd | React | 67.3 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only this one can show that it is busy and announce changes. Not found in this one: what it is for. |
| [ProgressIcon](antd-progressicon.md) | antd | React | 79.2 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only this one can show that it is busy and announce changes, and has a progress bar in text. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
