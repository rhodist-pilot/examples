---
name: SelectScrollArrow
repository: mui/base-ui
source: select/scroll-arrow/SelectScrollArrow.mjs
framework: React
written or installed: installed
author: MUI Team
score: 71.44
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input documentation
  - required input defaults
  - simple functions
  - typed inputs
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SelectScrollArrow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectScrollArrow
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SelectScrollArrow"]{1.0000, 1.0000, 0.5000, 0.0000, 0.8572, 0.8042, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: render, className, style, direction, keepMounted. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: render, className, style, direction, keepMounted. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: render, className, style, direction, keepMounted. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 19 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `SelectScrollArrow.mjs:19`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `SelectScrollArrow.mjs:20`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `SelectScrollArrow.mjs:21`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 23.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SelectScrollArrow"] --> u0["SelectScrollDownArrow"]
  c --> u1["SelectScrollUpArrow"]
```

**Components built on SelectScrollArrow**

- [SelectScrollDownArrow](base-ui-react-selectscrolldownarrow.md)
- [SelectScrollUpArrow](base-ui-react-selectscrolluparrow.md)

## Similarity

```mermaid
quadrantChart
    title SelectScrollArrow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectScrollArrow: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectScrollDownArrow: [0.29, 0.75]
    SelectScrollUpArrow: [0.29, 0.75]
    SelectScrollDownButton: [0.24, 0.47]
    SelectScrollUpButton: [0.24, 0.47]
    Countdown: [0.23, 0.51]
    NzMessage: [0.23, 0.53]
    NzMessageContainer: [0.23, 0.42]
    Statistic: [0.23, 0.67]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectScrollDownArrow](base-ui-react-selectscrolldownarrow.md) | @base-ui/react | React | 86.6 | Both can react to hover, be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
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
