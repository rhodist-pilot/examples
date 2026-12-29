---
name: CalendarHeader
repository: rhodist-pilot/ant-design
source: components/calendar/Header.tsx
framework: React
written or installed: written
owner: none
score: 76.97
findings:
  - accessibility tests
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CalendarHeader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CalendarHeader
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["CalendarHeader"]{1.0000, 1.0000, 0.6286, 0.2143, 0.7077, 0.5000, 0.8917, 1.0000, 1.0000, 0.3333, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className, style, prefixCls, value, validRange, generateConfig, locale, mode, fullscreen, onChange, onModeChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 188.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 639.2 KB of code from outside its repository, mostly from @rc-component/select, @rc-component/form, @rc-component/trigger. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 27.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["CalendarHeader"]
  p1["FormItemInputContext.Provider"] --> c
  p2["Group"] --> c
  p3["ModeSwitch"] --> c
  p4["MonthSelect"] --> c
  p5["Select"] --> c
  p6["YearSelect"] --> c
```

## Similarity

```mermaid
quadrantChart
    title CalendarHeader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CalendarHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    Group · antd: [0.50, 0.44]
    Radio: [0.48, 0.56]
    RadioButton: [0.48, 0.49]
    Checkbox: [0.38, 0.55]
    Group · antd: [0.38, 0.47]
    Transfer.List: [0.38, 0.47]
    Cell: [0.37, 0.29]
    Ellipsis: [0.37, 0.19]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Group · antd](antd-components-radio-group-group.md) | antd | React | 73.6 | Both can react to focus, and have text that can react to hover, carry a label and be pressed. | Not found in either: what it is for. |
| [Radio](antd-radio.md) | antd | React | 80.8 | Both have text that can react to hover, carry a label, be pressed and show content. | Only this one can react to focus. Not found in either: what it is for. |
| [RadioButton](antd-radiobutton.md) | antd | React | 76.6 | Both have text that can react to hover, carry a label, be pressed and show content. | Only this one can react to focus. Not found in either: what it is for. |
| [Checkbox](antd-checkbox.md) | antd | React | 80.0 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one can react to focus, and has text that can carry a label. Not found in either: what it is for. |
| [Group · antd](antd-components-checkbox-group-group.md) | antd | React | 75.3 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one can react to focus, and has text that can carry a label. Not found in either: what it is for. |
| [Transfer.List](antd-transfer-list.md) | antd | React | 74.9 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one can react to focus, and has text that can carry a label. Not found in either: what it is for. |
| [Cell](../rhodist-pilot-naive-ui/naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one can react to focus, and has text that can carry a label. Only Cell can appear elsewhere on the page. Not found in this one: what it is for. |
| [Ellipsis](../rhodist-pilot-naive-ui/naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one can react to focus, and has text that can carry a label. Only Ellipsis can appear elsewhere on the page. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
