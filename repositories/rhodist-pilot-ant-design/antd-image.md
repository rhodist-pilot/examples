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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 9 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 71.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 305.3 KB of code from outside its repository, mostly from @ant-design/cssinjs, @rc-component/util, @rc-component/image. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 11.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: wrapperStyle, prefixCls, className, style. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Valid examples.** Some code examples contain errors, so copying them won't work. Fix the syntax errors. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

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
