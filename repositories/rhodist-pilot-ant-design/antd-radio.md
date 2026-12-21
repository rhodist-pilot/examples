---
name: Radio
repository: rhodist-pilot/ant-design
source: components/radio/radio.tsx
framework: React
written or installed: written
owner: none
score: 80.77
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - keyboard operability
  - null tolerance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Radio

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Radio
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Radio"]{0.6667, 1.0000, 0.7500, 0.6875, 0.9077, 0.5000, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 28 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 92668 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 425.6 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 15259 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: classNames, styles, prefixCls, className, rootClassName, defaultChecked, checked, style, disabled, title, onChange, onClick, onMouseEnter, onMouseLeave, onKeyPress, onKeyDown, onFocus, onBlur, value, tabIndex, name, children, id, autoFocus, type, skipGroup, required. _Effort: small._

#### API Design

- **Input count.** The component takes 28 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RcCheckbox"] --> c["Radio"]
  p1["Wave"] --> c
  c --> u0["Group"]
  c --> u1["RadioButton"]
```

**Components built on Radio**

- [Group](antd-components-radio-group-group.md)
- [RadioButton](antd-radiobutton.md)

## Similarity

```mermaid
quadrantChart
    title Radio
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Radio: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioButton: [0.63, 0.43]
    Group · antd: [0.51, 0.38]
    Checkbox: [0.50, 0.49]
    Group · antd: [0.49, 0.41]
    Transfer.List: [0.49, 0.40]
    CalendarHeader: [0.48, 0.44]
    Cell: [0.47, 0.22]
    Ellipsis: [0.47, 0.13]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RadioButton](antd-radiobutton.md) | antd | React | 76.6 | Both have text that can react to hover, carry a label, be pressed and show content. | Not found in either: what it is for. |
| [Group · antd](antd-components-radio-group-group.md) | antd | React | 73.6 | Both have text that can react to hover, carry a label, be pressed and show content. | Only Group · antd can react to focus. Not found in either: what it is for. |
| [Checkbox](antd-checkbox.md) | antd | React | 80.0 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one has text that can carry a label. Not found in either: what it is for. |
| [Group · antd](antd-components-checkbox-group-group.md) | antd | React | 75.3 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one has text that can carry a label. Only Group · antd has room for content. Not found in either: what it is for. |
| [Transfer.List](antd-transfer-list.md) | antd | React | 74.9 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one has text that can carry a label. Only Transfer.List has room for content. Not found in either: what it is for. |
| [CalendarHeader](antd-calendarheader.md) | antd | React | 77.0 | Both have text that can react to hover, carry a label, be pressed and show content. | Only CalendarHeader can react to focus. Not found in either: what it is for. |
| [Cell](../rhodist-pilot-naive-ui/naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one has text that can carry a label. Only Cell can appear elsewhere on the page, and has room for content. Not found in this one: what it is for. |
| [Ellipsis](../rhodist-pilot-naive-ui/naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one has text that can carry a label. Only Ellipsis can appear elsewhere on the page, and has room for content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
