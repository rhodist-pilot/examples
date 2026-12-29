---
name: Countdown
repository: rhodist-pilot/ant-design
source: components/statistic/Countdown.tsx
framework: React
written or installed: written
owner: none
score: 72.16
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Countdown

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Countdown
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Countdown"]{1.0000, 0.4286, 0.2143, 0.8769, 0.5000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 22 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: format, onFinish, onChange, prefixCls, className, classNames, styles, rootClassName, style, value, valueStyle, valueRender, title, prefix, suffix, loading, onMouseEnter, onMouseLeave, formatter, decimalSeparator, groupSeparator, precision. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 22 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: valueRender (slot), title (slot), prefix (slot), suffix (slot). Rename them to match. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 95.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 308.5 KB of code from outside its repository, mostly from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 15.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["StatisticTimer"] --> c["Countdown"]
```

## Similarity

```mermaid
quadrantChart
    title Countdown
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Countdown: [0.93, 0.50] radius: 8, color: #1a7f37
    Statistic: [0.50, 0.66]
    StatisticTimer: [0.50, 0.52]
    NzMessage: [0.40, 0.51]
    NzMessageContainer: [0.40, 0.41]
    Card: [0.34, 0.70]
    NzCard: [0.34, 0.49]
    NzCountdown: [0.34, 0.51]
    NzStatistic: [0.34, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Statistic](antd-statistic.md) | antd | React | 81.9 | Both can react to hover and appear only sometimes, have text that can show content, and have a list item in a list. | Not found in either: what it is for. |
| [StatisticTimer](antd-statistictimer.md) | antd | React | 73.3 | Both can react to hover and appear only sometimes, have text that can show content, and have a list item in a list. | Not found in either: what it is for. |
| [NzMessage](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmessage.md) | ng-zorro-antd | Angular | 73.0 | Both can react to hover and appear only sometimes, and have text that can show content. | Only this one has a list item in a list. Not found in either: what it is for. |
| [NzMessageContainer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) | ng-zorro-antd | Angular | 66.5 | Both can react to hover and appear only sometimes, and have text that can show content. | Only this one has a list item in a list. Not found in either: what it is for. |
| [Card](antd-card.md) | antd | React | 84.0 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a heading. | Only this one can react to hover. Not found in either: what it is for. |
| [NzCard](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcard.md) | ng-zorro-antd | Angular | 71.5 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a heading. | Only this one can react to hover. Not found in either: what it is for. |
| [NzCountdown](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcountdown.md) | ng-zorro-antd | Angular | 72.5 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a heading. | Only this one can react to hover. Not found in either: what it is for. |
| [NzStatistic](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzstatistic.md) | ng-zorro-antd | Angular | 70.5 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a heading. | Only this one can react to hover. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
