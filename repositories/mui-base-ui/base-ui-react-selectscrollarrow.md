---
name: SelectScrollArrow
repository: mui/base-ui
source: select/scroll-arrow/SelectScrollArrow.mjs
framework: React
written or installed: installed
author: MUI Team
score: 70.47
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input documentation
  - required input defaults
  - simple functions
  - typed inputs
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SelectScrollArrow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectScrollArrow
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SelectScrollArrow"]{1.0000, 1.0000, 0.5000, 0.0000, 0.8572, 0.8042, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render, className, style, direction, keepMounted. _Effort: small._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'render', 'className', 'style', 'direction', 'keepMounted', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: render, className, style, direction, keepMounted. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 19. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `SelectScrollArrow.mjs:19`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `SelectScrollArrow.mjs:20`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `SelectScrollArrow.mjs:21`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 23111 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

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
    SelectScrollDownArrow: [0.29, 0.77]
    SelectScrollUpArrow: [0.29, 0.77]
    SelectScrollDownButton: [0.24, 0.49]
    SelectScrollUpButton: [0.24, 0.49]
    Countdown: [0.23, 0.53]
    NzMessage: [0.23, 0.54]
    NzMessageContainer: [0.23, 0.43]
    Statistic: [0.23, 0.69]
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

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
