---
name: Statistic
repository: rhodist-pilot/ant-design
source: components/statistic/Statistic.tsx
framework: React
written or installed: written
owner: none
score: 81.91
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Statistic

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Statistic
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Statistic"]{1.0000, 0.5344, 0.7204, 0.8769, 0.5000, 1.0000, 1.0000, 1.0000, 0.2105, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 15 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 92431 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 308.5 KB of code from outside its repository, most of it from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 14956 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 19 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: valueRender (slot), title (slot), prefix (slot), suffix (slot). _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, classNames, styles, rootClassName, style, value, valueStyle, valueRender, title, prefix, suffix, loading, onMouseEnter, onMouseLeave, formatter, decimalSeparator, groupSeparator, precision. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Skeleton"] --> c["Statistic"]
  p1["StatisticNumber"] --> c
  c --> u0["StatisticTimer"]
```

**Components built on Statistic**

- [StatisticTimer](antd-statistictimer.md)

## Similarity

```mermaid
quadrantChart
    title Statistic
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Statistic: [0.93, 0.50] radius: 8, color: #1a7f37
    Countdown: [0.50, 0.34]
    StatisticTimer: [0.50, 0.36]
    NzMessage: [0.40, 0.35]
    NzMessageContainer: [0.40, 0.24]
    Card: [0.34, 0.54]
    NzCard: [0.34, 0.33]
    NzCountdown: [0.34, 0.34]
    NzStatistic: [0.34, 0.31]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Countdown](antd-countdown.md) | antd | React | 72.2 | Both can react to hover and appear only sometimes, have text that can show content, and have a list item in a list. | Not found in either: what it is for. |
| [StatisticTimer](antd-statistictimer.md) | antd | React | 73.3 | Both can react to hover and appear only sometimes, have text that can show content, and have a list item in a list. | Not found in either: what it is for. |
| [NzMessage](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmessage.md) | ng-zorro-antd | Angular | 73.0 | Both can react to hover and appear only sometimes, and have text that can show content. | Only this one has a list item in a list. Not found in either: what it is for. |
| [NzMessageContainer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) | ng-zorro-antd | Angular | 66.5 | Both can react to hover and appear only sometimes, and have text that can show content. | Only this one has a list item in a list. Not found in either: what it is for. |
| [Card](antd-card.md) | antd | React | 84.0 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a heading. | Only this one can react to hover. Not found in either: what it is for. |
| [NzCard](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcard.md) | ng-zorro-antd | Angular | 71.5 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a heading. | Only this one can react to hover. Not found in either: what it is for. |
| [NzCountdown](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcountdown.md) | ng-zorro-antd | Angular | 72.5 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a heading. | Only this one can react to hover. Not found in either: what it is for. |
| [NzStatistic](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzstatistic.md) | ng-zorro-antd | Angular | 70.5 | Both can appear only sometimes, have text that can show content, and have a list item in a list and a heading. | Only this one can react to hover. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
