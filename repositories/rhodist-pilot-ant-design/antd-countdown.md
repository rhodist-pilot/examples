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
rhodist version: source-28849daf2d67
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

- **Missing optional inputs.** Add defensive access for the 22 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: format, onFinish, onChange, prefixCls, className, classNames, styles, rootClassName, style, value, valueStyle, valueRender, title, prefix, suffix, loading, onMouseEnter, onMouseLeave, formatter, decimalSeparator, groupSeparator, precision. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input count.** The component takes 22 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: valueRender (slot), title (slot), prefix (slot), suffix (slot). _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 95847 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 308.5 KB of code from outside its repository, most of it from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 15546 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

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
