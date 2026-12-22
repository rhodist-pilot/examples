---
name: Progress
repository: rhodist-pilot/ant-design
source: components/image/Progress.tsx
framework: React
written or installed: written
owner: none
score: 67.14
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - semantic elements
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Progress

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Progress
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Progress"]{0.8000, 1.0000, 0.5000, 0.2143, 0.5400, 0.5000, 1.0000, 1.0000, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, percent, render, classNames, styles, rootClassName, rootStyle, width, height. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: render (slot). _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 27.7 KB of code from outside its repository, most of it from @rc-component/util, is-mobile, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Progress"] --> u0["Image"]
```

**Components built on Progress**

- [Image](antd-image.md)

## Similarity

```mermaid
quadrantChart
    title Progress
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Progress: [0.93, 0.50] radius: 8, color: #1a7f37
    Image: [0.48, 0.63]
    InternalTable: [0.30, 0.56]
    Mentions: [0.30, 0.65]
    Spin: [0.30, 0.81]
    Table: [0.30, 0.58]
    List: [0.28, 0.72]
    ComboboxEmpty: [0.26, 0.82]
    ComboboxStatus: [0.26, 0.82]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Image](antd-image.md) | antd | React | 74.9 | Both can show that it is busy, keep a value within limits and hold a value, and have a status that can announce changes. | Not found in either: what it is for. |
| [InternalTable](antd-internaltable.md) | antd | React | 70.7 | Both can show that it is busy, keep a value within limits, announce changes and hold a value. | Only this one can carry a label. Only InternalTable has a progress bar that can draw a picture, and has a progress bar in text. Not found in either: what it is for. |
| [Mentions](antd-mentions.md) | antd | React | 76.4 | Both can show that it is busy, keep a value within limits, announce changes and hold a value. | Only this one can carry a label. Only Mentions has a progress bar that can draw a picture, and has a progress bar in text. Not found in either: what it is for. |
| [Spin](antd-spin.md) | antd | React | 85.6 | Both can show that it is busy, keep a value within limits, announce changes and hold a value. | Only this one can carry a label. Only Spin has a progress bar that can draw a picture, and has a progress bar in text. Not found in either: what it is for. |
| [Table](antd-table.md) | antd | React | 71.7 | Both can show that it is busy, keep a value within limits, announce changes and hold a value. | Only this one can carry a label. Only Table has a progress bar that can draw a picture, and has a progress bar in text. Not found in either: what it is for. |
| [List](antd-list.md) | antd | React | 80.3 | Both can show that it is busy, keep a value within limits, announce changes and hold a value. | Only List has a progress bar that can draw a picture, has an image that can show an image or media, and has a progress bar in text. Not found in either: what it is for. |
| [ComboboxEmpty](../mui-base-ui/base-ui-react-comboboxempty.md) | @base-ui/react | React | 86.6 | Both can show content, and have a status that can announce changes. | Only this one can show that it is busy, keep a value within limits and hold a value. Only ComboboxEmpty has a status that can show content. Not found in this one: what it is for. |
| [ComboboxStatus](../mui-base-ui/base-ui-react-comboboxstatus.md) | @base-ui/react | React | 86.6 | Both can show content, and have a status that can announce changes. | Only this one can show that it is busy, keep a value within limits and hold a value. Only ComboboxStatus has a status that can show content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
