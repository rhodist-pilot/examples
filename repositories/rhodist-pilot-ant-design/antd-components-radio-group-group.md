---
name: Group
repository: rhodist-pilot/ant-design
source: components/radio/group.tsx
framework: React
written or installed: written
owner: none
score: 73.63
findings:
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
  - semantic elements
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Group

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Group
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Group"]{0.5000, 1.0000, 0.7697, 0.2143, 0.9077, 0.5000, 1.0000, 1.0000, 0.8000, 0.1400, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 18 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: defaultValue, value, onChange, size, disabled, onMouseEnter, onMouseLeave, name, children, id, optionType, orientation, buttonStyle, onFocus, onBlur, block, vertical, classNames, styles, prefixCls, className, rootClassName, options, style, role. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 99.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 425.6 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 16.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Radio"] --> c["Group"]
  p1["RadioGroupContextProvider"] --> c
  c --> u0["CalendarHeader"]
```

**Components built on Group**

- [CalendarHeader](antd-calendarheader.md)

## Similarity

```mermaid
quadrantChart
    title Group
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Group · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    Radio: [0.51, 0.62]
    RadioButton: [0.51, 0.55]
    CalendarHeader: [0.50, 0.56]
    Checkbox: [0.40, 0.61]
    Group · antd: [0.40, 0.53]
    Transfer.List: [0.40, 0.52]
    Cell: [0.39, 0.34]
    Ellipsis: [0.39, 0.25]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Radio](antd-radio.md) | antd | React | 80.8 | Both have text that can react to hover, carry a label, be pressed and show content. | Only this one can react to focus. Not found in either: what it is for. |
| [RadioButton](antd-radiobutton.md) | antd | React | 76.6 | Both have text that can react to hover, carry a label, be pressed and show content. | Only this one can react to focus. Not found in either: what it is for. |
| [CalendarHeader](antd-calendarheader.md) | antd | React | 77.0 | Both can react to focus, and have text that can react to hover, carry a label and be pressed. | Not found in either: what it is for. |
| [Checkbox](antd-checkbox.md) | antd | React | 80.0 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one can react to focus, and has text that can carry a label. Not found in either: what it is for. |
| [Group · antd](antd-components-checkbox-group-group.md) | antd | React | 75.3 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one can react to focus, and has text that can carry a label. Not found in either: what it is for. |
| [Transfer.List](antd-transfer-list.md) | antd | React | 74.9 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one can react to focus, and has text that can carry a label. Not found in either: what it is for. |
| [Cell](../rhodist-pilot-naive-ui/naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one can react to focus, and has text that can carry a label. Only Cell can appear elsewhere on the page. Not found in this one: what it is for. |
| [Ellipsis](../rhodist-pilot-naive-ui/naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one can react to focus, and has text that can carry a label. Only Ellipsis can appear elsewhere on the page. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
