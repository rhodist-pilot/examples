---
name: StatisticTimer
repository: rhodist-pilot/ant-design
source: components/statistic/Timer.tsx
framework: React
written or installed: written
owner: none
score: 73.28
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
rhodist version: source-253f0ffe9790
---

# StatisticTimer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title StatisticTimer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["StatisticTimer"]{1.0000, 0.4388, 0.2267, 0.8769, 0.5000, 1.0000, 1.0000, 0.1364, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 19 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: type, format, onChange, formatter, decimalSeparator, groupSeparator, precision, prefixCls, className, classNames, styles, rootClassName, style, value, valueStyle, valueRender, title, prefix, suffix, loading, onMouseEnter, onMouseLeave. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 23 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: valueRender (slot), title (slot), prefix (slot), suffix (slot). Rename them to match. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 95.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 308.5 KB of code from outside its repository, mostly from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 15.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Timer.tsx:58`: React Hook useEffect has a missing dependency: 'update'
  - `Timer.tsx:79`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Statistic"] --> c["StatisticTimer"]
  c --> u0["Countdown"]
```

**Components built on StatisticTimer**

- [Countdown](antd-countdown.md)

## Similarity

```mermaid
quadrantChart
    title StatisticTimer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    StatisticTimer: [0.93, 0.50] radius: 8, color: #1a7f37
    Countdown: [0.50, 0.48]
    Statistic: [0.50, 0.64]
    NzMessage: [0.40, 0.50]
    NzMessageContainer: [0.40, 0.39]
    Card: [0.34, 0.68]
    NzCard: [0.34, 0.47]
    NzCountdown: [0.34, 0.49]
    NzStatistic: [0.34, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Countdown](antd-countdown.md) | antd | React | 72.2 | Both can react to hover and appear only sometimes, have text that can show content, and have a list item in a list. | Not found in either: what it is for. |
| [Statistic](antd-statistic.md) | antd | React | 81.9 | Both can react to hover and appear only sometimes, have text that can show content, and have a list item in a list. | Not found in either: what it is for. |
| [NzMessage](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmessage.md) | ng-zorro-antd | Angular | 73.0 | Both can react to hover and appear only sometimes, and have text that can show content. | Only this one has a list item in a list. Not found in either: what it is for. |
| [NzMessageContainer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) | ng-zorro-antd | Angular | 66.5 | Both can react to hover and appear only sometimes, and have text that can show content. | Only this one has a list item in a list. Not found in either: what it is for. |
| [Card](antd-card.md) | antd | React | 84.0 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a heading. | Only this one can react to hover. Not found in either: what it is for. |
| [NzCard](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcard.md) | ng-zorro-antd | Angular | 71.5 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a heading. | Only this one can react to hover. Not found in either: what it is for. |
| [NzCountdown](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcountdown.md) | ng-zorro-antd | Angular | 72.5 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a heading. | Only this one can react to hover. Not found in either: what it is for. |
| [NzStatistic](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzstatistic.md) | ng-zorro-antd | Angular | 70.5 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a heading. | Only this one can react to hover. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
