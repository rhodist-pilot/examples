---
name: SelectScrollDownArrow
repository: mui/base-ui
source: select/scroll-down-arrow/SelectScrollDownArrow.mjs
framework: React
written or installed: installed
author: MUI Team
score: 86.57
findings:
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SelectScrollDownArrow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectScrollDownArrow
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["SelectScrollDownArrow"]{1.0000, 0.8000, 1.0000, 0.8572, 0.9167, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 23.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["SelectScrollArrow"] --> c["SelectScrollDownArrow"]
```

## Similarity

```mermaid
quadrantChart
    title SelectScrollDownArrow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectScrollDownArrow: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectScrollArrow: [0.29, 0.25]
    SelectScrollUpArrow: [0.29, 0.50]
    SelectScrollDownButton: [0.24, 0.22]
    SelectScrollUpButton: [0.24, 0.22]
    Countdown: [0.23, 0.26]
    NzMessage: [0.23, 0.27]
    NzMessageContainer: [0.23, 0.17]
    Statistic: [0.23, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectScrollArrow](base-ui-react-selectscrollarrow.md) | @base-ui/react | React | 71.4 | Both can react to hover, be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [SelectScrollUpArrow](base-ui-react-selectscrolluparrow.md) | @base-ui/react | React | 86.6 | Both can react to hover, be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [SelectScrollDownButton](../rhodist-pilot-bits-ui/bits-ui-selectscrolldownbutton.md) | bits-ui | Svelte | 69.8 | Both can react to hover, be hidden, appear only sometimes and show content. | Only SelectScrollDownButton can be pressed. Not found in this one: what it is for and what it is made of. Not found in SelectScrollDownButton: what it is for. |
| [SelectScrollUpButton](../rhodist-pilot-bits-ui/bits-ui-selectscrollupbutton.md) | bits-ui | Svelte | 69.8 | Both can react to hover, be hidden, appear only sometimes and show content. | Only SelectScrollUpButton can be pressed. Not found in this one: what it is for and what it is made of. Not found in SelectScrollUpButton: what it is for. |
| [Countdown](../rhodist-pilot-ant-design/antd-countdown.md) | antd | React | 72.2 | Both can react to hover, appear only sometimes and show content. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. Not found in Countdown: what it is for. |
| [NzMessage](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmessage.md) | ng-zorro-antd | Angular | 73.0 | Both can react to hover, appear only sometimes and show content. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. Not found in NzMessage: what it is for. |
| [NzMessageContainer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) | ng-zorro-antd | Angular | 66.5 | Both can react to hover, appear only sometimes and show content. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. Not found in NzMessageContainer: what it is for. |
| [Statistic](../rhodist-pilot-ant-design/antd-statistic.md) | antd | React | 81.9 | Both can react to hover, appear only sometimes and show content. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. Not found in Statistic: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
