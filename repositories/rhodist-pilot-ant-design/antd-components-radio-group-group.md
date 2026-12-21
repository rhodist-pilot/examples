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
rhodist version: source-42e1f44fabbe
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

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 18 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: defaultValue, value, onChange, size, disabled, onMouseEnter, onMouseLeave, name, children, id, optionType, orientation, buttonStyle, onFocus, onBlur, block, vertical, classNames, styles, prefixCls, className, rootClassName, options, style, role. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 99358 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 425.6 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 16224 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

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
