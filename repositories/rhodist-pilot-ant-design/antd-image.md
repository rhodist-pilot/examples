---
name: Image
repository: rhodist-pilot/ant-design
source: components/image/index.tsx
framework: React
written or installed: written
owner: none
score: 74.9
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - element access
  - example validity
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - validated urls
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Image

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Image
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Image"]{1.0000, 0.6000, 0.7059, 0.5400, 0.5000, 0.9875, 1.0000, 0.1000, 0.7500, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 71039 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 305.3 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @rc-component/image. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11023 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: preview, wrapperStyle, classNames, styles, placeholder, prefixCls, className, rootClassName, style, fallback. _Effort: small._
- **Valid examples.** Fix the syntax errors in the code examples. Invalid examples waste the consumer's time and erode trust in the rest of the documentation. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Progress"] --> c["Image"]
  p1["RcImage"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Image
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Image: [0.93, 0.50] radius: 8, color: #1a7f37
    Progress: [0.48, 0.37]
    InternalTable: [0.30, 0.43]
    Mentions: [0.30, 0.53]
    Spin: [0.30, 0.68]
    Table: [0.30, 0.45]
    List: [0.28, 0.59]
    ComboboxEmpty: [0.26, 0.69]
    ComboboxStatus: [0.26, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Progress](antd-components-image-progress-progress.md) | antd | React | 67.1 | Both can show that it is busy, keep a value within limits and hold a value, and have a status that can announce changes. | Not found in either: what it is for. |
| [InternalTable](antd-internaltable.md) | antd | React | 70.7 | Both can show that it is busy, keep a value within limits, announce changes and hold a value. | Only this one can carry a label. Only InternalTable has a progress bar that can draw a picture, and has a progress bar in text. Not found in either: what it is for. |
| [Mentions](antd-mentions.md) | antd | React | 76.4 | Both can show that it is busy, keep a value within limits, announce changes and hold a value. | Only this one can carry a label. Only Mentions has a progress bar that can draw a picture, and has a progress bar in text. Not found in either: what it is for. |
| [Spin](antd-spin.md) | antd | React | 85.6 | Both can show that it is busy, keep a value within limits, announce changes and hold a value. | Only this one can carry a label. Only Spin has a progress bar that can draw a picture, and has a progress bar in text. Not found in either: what it is for. |
| [Table](antd-table.md) | antd | React | 71.7 | Both can show that it is busy, keep a value within limits, announce changes and hold a value. | Only this one can carry a label. Only Table has a progress bar that can draw a picture, and has a progress bar in text. Not found in either: what it is for. |
| [List](antd-list.md) | antd | React | 80.3 | Both can show that it is busy, keep a value within limits, announce changes and hold a value. | Only List has a progress bar that can draw a picture, has an image that can show an image or media, and has a progress bar in text. Not found in either: what it is for. |
| [ComboboxEmpty](../mui-base-ui/base-ui-react-comboboxempty.md) | @base-ui/react | React | 86.6 | Both can show content, and have a status that can announce changes. | Only this one can show that it is busy, keep a value within limits and hold a value. Only ComboboxEmpty has a status that can show content. Not found in this one: what it is for. |
| [ComboboxStatus](../mui-base-ui/base-ui-react-comboboxstatus.md) | @base-ui/react | React | 86.6 | Both can show content, and have a status that can announce changes. | Only this one can show that it is busy, keep a value within limits and hold a value. Only ComboboxStatus has a status that can show content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
