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
rhodist version: source-253f0ffe9790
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

- **Optional inputs left out.** The component uses 28 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 92.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 425.6 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 15.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, rootClassName, onClick, onMouseEnter, onMouseLeave, onKeyPress, onKeyDown, onFocus, onBlur, tabIndex, children, autoFocus, type, skipGroup. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input count.** The component takes 28 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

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
    Transfer.List: [0.49, 0.41]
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
| [Transfer.List](antd-transfer-list.md) | antd | React | 75.5 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one has text that can carry a label. Only Transfer.List has room for content. Not found in either: what it is for. |
| [CalendarHeader](antd-calendarheader.md) | antd | React | 77.0 | Both have text that can react to hover, carry a label, be pressed and show content. | Only CalendarHeader can react to focus. Not found in either: what it is for. |
| [Cell](../rhodist-pilot-naive-ui/naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one has text that can carry a label. Only Cell can appear elsewhere on the page, and has room for content. Not found in this one: what it is for. |
| [Ellipsis](../rhodist-pilot-naive-ui/naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one has text that can carry a label. Only Ellipsis can appear elsewhere on the page, and has room for content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
